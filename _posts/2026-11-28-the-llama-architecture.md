---
title:  "The LLaMA Architecture"
date:   2026-11-28
categories: LLM
description: The architectural changes to Llama since the original transformer architecture
---

Written for my [other post]({% post_url 2026-11-28-making-an-inference-engine %}), which hands off the Llama 3 explanation to this one.

LLaMA (Large Language Model Meta AI) is a family of transformer models that was first released by Meta in 2023. In my previous post, I optimize for a Llama 3 model, which differs from the original Transformer in a few ways. Though it's been a while and Llama 3 is now largely obsolete, it's still immensely useful for learning. That's why the rest of this post is focused on how the Llama 3 model diverged from the original Transformer architecture, and why.

## Llama 1
The first generation of Llama models was introduced on February 24, 2023, and its weights leaked on March 3, 2023. These changes make up the core decoder-only blocks that defined Llama models.

### Pre-norm

In the traditional transformer architecture, there's a Layer Normalization step after the attention and feed-forward network (FFN) outputs are added back into the main flow, called Post Layer Normalization (Post-LN). While the residual connections let the gradient flow all the way back to the first blocks, this placement means that backward flow is "impacted" by every single normalization.

Imagine you're squeezing the flow through a pipe. At each residual path, fluid is introduced, increasing our flow area. But at each layer normalization, all that flow is funneled and compressed. As the first layer's flow goes through all the funnels, it'll end up compressed many times and won't make much of an impact on the total flow area at the end.

But what about the flow introduced at the very last step? It only gets compressed once! Hence, the end water volume is largely made up of the flow introduced at the last few steps. Since those last layers have the most influence over the output, they also receive the largest gradients. This is imbalanced with the small gradients reaching the very first layers, whose flow has been compressed many times by many funnels.

These large gradients can create sporadic jumps in weights (impacting optimal gradient descent) and mess up adaptive optimizers. [Xiong et al.](https://arxiv.org/abs/2002.04745) investigated this, and demonstrated why warmup steps are necessary. In warmup, the learning rate slowly ramps up, so the initial steps are appropriately sized, despite the large gradients. As training settles, those gradients calm down, and the full learning rate becomes safe to use.

The alternative is Pre-LN: placing the normalization right before activations are fed into the residual paths, away from the main path.

![Post-LN and Pre-LN Transformer layers side by side](/assets/img/prevspostln.png){: width="622" height="578" }
_Post-LN (a) vs. Pre-LN (b). Image credit: [Xiong et al.](https://arxiv.org/abs/2002.04745)_

Going back to our pipe analogy, what if when we divert fluid away into each residual path, we funnel it into a constant-size pipe? Then, when it's reintroduced, even after all the changes in pressure or area across the pipe, it'll be on a similar scale to all the other residual paths that get reintroduced. This allows the flow area of our main pipe to scale linearly with the introductions of each residual path, and we can attribute relatively equal contributions back to each residual path.

This is the concept behind Pre-LN, which creates more stable training and clearer paths back to each sublayer. Further, it means warmup steps aren't as necessary anymore.

### RMSNorm vs. LayerNorm

The main purpose of LayerNorm is to normalize each token's vector across its features to zero mean and unit variance. This helps with Internal Covariate Shift (as lower layers update their weights, each layer above keeps chasing a moving target) and keeps the bounds of the input relatively stable, promoting cleaner gradient flow and faster convergence. Further, learnable parameters shift and scale this normalized distribution, allowing us to further optimize the distribution passed into later layers.

*The LayerNorm equation*

$$
y = \frac{x - \mu}{\sqrt{\sigma^2 + \epsilon}} \odot \gamma + \beta
$$

Root Mean Square normalization (RMSNorm) removes the mean-shifting part. Instead of zero-centering the data and then scaling, it divides by the vector's root mean square, its overall magnitude.

*The RMSNorm equation*

$$
y = \frac{x}{\sqrt{\frac{1}{n}\sum_{i=1}^{n} x_i^2 + \epsilon}} \odot \gamma
$$

Why is this better? It was empirically measured to perform about the same as LayerNorm (as demonstrated by [Zhang & Sennrich](https://arxiv.org/abs/1910.07467)). Further, it removes the mean computation and the learnable shift parameter, $$ \beta $$. One argument is that keeping the mean preserves information the network can use. The counterargument is that an unnormalized mean is exactly what normalization is meant to remove. In practice it doesn't seem to matter. Zhang & Sennrich hypothesized that LayerNorm's benefit comes mostly from rescaling, and re-centering turns out to be unnecessary.

In many models, this optimization sits in the "might as well" category. It could be better, it could be worse. But as far as we know, it performs about the same in reported experiments and saves a little bit of time. Time is money I guess, especially at the scale of modern compute.

### RoPE (Rotary Positional Embeddings)

First, let's consider why positional embeddings came to be. If I want to understand the sentence "I like dogs more than cats", it's incredibly important to know whether the word "dogs" came before "cats".

Before the transformer, iterative generation was primarily performed by Recurrent Neural Networks, where the outputs fed back into the model. Hence, it was quite easy to determine placement relative to the next forward pass, since you can effectively "check" how many time steps ago it was.

Then came the transformer, where self-attention combined with causal attention masks means we can train many passes of generation all in parallel. But with self-attention, where you check how much each word contributes to your understanding, there's no built-in sense of word order anymore! It's all done in parallel.

In the transformer architecture, this was done with sinusoidal embeddings, where you add a vector generated from sinusoidal functions of the token's position onto the word's embedding. Stacking a bunch of different functions, all cycling at different rates, creates a unique pattern for each position.

Now, you can know that "dogs" is at position 3, and "cats" is at position 6. But let's say we've trained on this sentence and now want to understand the same sentence, except it's preceded by "bruh".

That "bruh" is a filler word, and it barely changes our understanding, at least of whether the speaker likes dogs more than cats. But now "dogs" is at position 4 and "cats" is at position 7! We haven't trained on that.

Often, what matters more is the relative positioning between words. While sinusoidal positional embeddings do create unique patterns that allow us to learn the absolute placement of tokens, they don't represent the *distance* between words, as the model struggles to learn to subtract between the positions.

Rotary Positional Embeddings solve this by rotating each token's query and key vectors. At a defined frequency, each token's query and key representation will be rotated by an amount proportional to its absolute position. An interesting property, however, is that if you rotate two vectors by the same amount, their dot product (like the one we take in Scaled Dot-Product Attention) doesn't change. The dot product between v1 and v2, rotated by 2 and 6 degrees respectively, is the same as their dot product had they been rotated by 3 and 7 degrees respectively. Both vectors shifted by the same one degree, so their position relative to each other is unchanged.

### SwiGLU (Swish-Gated Linear Unit)

SwiGLU was introduced in Noam Shazeer's [paper](https://arxiv.org/abs/2002.05202), which showed it empirically performs better than traditional ReLU feed-forward layers.

SwiGLU consists of three components: the SiLU (Sigmoid Linear Unit) gate, the original linear projection "up" path, and the output projection.

$$
\text{SwiGLU}(x) = W_{\text{down}}\left[\text{SiLU}(W_{\text{gate}}\,x) \odot (W_{\text{up}}\,x)\right]
$$

The first idea is a different kind of gate. ReLU gates inputs by whether they're positive or negative (negative inputs simply go to zero). However, this prevents us from choosing how much of each input to accept, as it's either gated or it's not. With the output of the sigmoid linear unit multiplied element-wise with the up path, we can let each element pass through a variable amount.

(Note: SwiGLU does not pass the up projection into the SiLU; rather, it projects the input, passes it into the SiLU to form our gate, then applies the gate by multiplying element-wise.)

Secondly, it uses a SiLU instead of a ReLU. While a ReLU cuts off the gradient once it reaches negative territory, a SiLU's gradient is nonzero almost everywhere (it's exactly zero only at its minimum, around x = −1.28) and fades out smoothly for very negative inputs, so neurons that go negative can still recover.

![ReLU and SiLU activation curves](/assets/img/relu-vs-silu.svg){: width="560" height="360" }
_ReLU vs. SiLU. SiLU dips slightly below zero and bends smoothly instead of cutting off at zero._

This creates three weight matrices (one for projection into the SiLU/Swish, one into the up path, and one to project back into the embedding dimension), compared to the ReLU network's two. Thankfully, it has been measured to perform better than a ReLU network with the same number of parameters (achieved by giving SwiGLU a hidden dimension 2/3 the size of the ReLU network's).

## Llama 2

Llama 2 was the first model Meta released publicly, and it came with even more changes. Released after the hype of the Llama 1 leak, it broadened its use cases beyond academia into consumer and commercial use.

### GQA (Grouped-Query Attention)

A theme all throughout has been balancing capabilities with computational and memory overhead. This is perfectly illustrated by the difference between multi-head attention (MHA) and multi-query attention (MQA). Whereas MHA provides each attention head with its own pair of keys and values, MQA keeps one key and one value for *all* the attention heads.

Intuitively, there's room for improvement. Each query has learned and adapted to look in a different way (or at least it should have, otherwise what's the point of keeping so many attention heads). Matching them all to the same set seems a little limiting. Of course a single key-value head can't generalize to every one of them.

Yet at the same time, personalizing every one doesn't seem the greatest either. Multiple queries can adapt to the same KV head, and they'll each learn their own novelties as training goes on, despite matching with the same puzzle piece. So, why don't we just add a little bit of spice? Multiple queries share each KV head, with fewer KV heads than queries, but more than just one.

This way, each token takes up less memory in the KV cache, since fewer key and value vectors need to be stored for it. Our model is also a little smarter than MQA, as the different KV heads can introduce more variation and hence specialization, getting the best of both worlds.


## Llama 3

Llama 3, which is still widely used in simple LLM workflows and learning contexts, made a lot of big changes. To name a few:
1. Trained on 15 trillion tokens, about 7x Llama 2's 2 trillion
2. Switched from a 32k-token SentencePiece tokenizer to a 128k-token tokenizer built on OpenAI's tiktoken, packing text into fewer tokens and improving multilingual support
3. Better post-training, combining supervised fine-tuning, rejection sampling, proximal policy optimization, and direct preference optimization

However, it largely kept the architecture the same. The Transformer architecture works, it keeps improving as training pipelines scale, and there are so many improvements that can be made outside of just the pretraining phase.

## Conclusion

Llama was transformational for the open weight and local LLM landscape. Who knows if we'd ever have the amount of competition among open-weight models if someone wasn't first inspired by Llama. Further, it started the trend of allowing people to run LLMs on their own hardware, and take control of the entire flow. Though LLMs have made many, many improvements since the base Llama architecture, we should all thank the Zuck for paving the way.
