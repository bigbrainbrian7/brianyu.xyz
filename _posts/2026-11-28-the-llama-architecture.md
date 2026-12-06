---
title:  "The LLaMA Architecture"
date:   2026-11-29
categories: LLM


description: The architectural changes to LLaMa since the original transformer architecture
---

Written for my [other post]({% post_url 2026-11-28-making-an-inference-engine %}), where I delegate the Llama 3 explanation to here. 

LLaMA (Large Language Model Meta AI) is a family of transformer models that was first released by Meta in 2023. In my previous post, I'm optimizing for a Llama 3 model, which had some differences. Though it's been a while, and Llama 3 is largely obsolete, they're immensely useful for learning scenarios. That's' why the rest of this post is focused on how the Llama 3 model diverged from the original Transformer architecture, and why.

## Llama 1
The first generation of Llama models, introduced in February 24, 2023, and leaked on March 3, 2023. These changes make up the core decoder-only blocks that defined Llama models.

### Pre-norm

In the traditional transformer architecture, there's a Layer Normalization step after the attention and feed-forward network (FFN) outputs are added back into the main flow, called Post Layer Normalization (Post-LN). While these residual steps ensure that the gradient can flow all the way back to the first blocks, it causes that backward flow to be "impacted" by every single normalization.

Imagine you're squeezing the flow through a pipe. At each residual path, fluid is introduced, increasing our flow area. But at each layer normalization, all that flow is funneled and compressed. As the first layer's flow goes through all the funnels, it'll end up getting compressed a bunch, and not create a huge impact in the total flow area at the end. 

But what about the flow introduced at the very last step? It only gets compressed once! Hence, the end water volume is largely comprised of the flow introduced at the last few steps, representing the large gradients. This is imbalanced with the small gradients from the very start, which have gotten compressed many times by many funnels.

These large gradients can create sporadic jumps in weights (impacting optimal gradient descent) and mess up adaptive optimizers. [Xiong et. al](https://arxiv.org/abs/2002.04745) investigated this, and demonstrated why warmup steps are necessary. In warmup, the learning rate slowly ramps up, so the initial steps are appropriately sized, despite the large gradients. Eventually, as the top layer reaches an optimal token distribution, it's gradient will decrease, balancing out with the lower layers, creating a more uniform distribution of gradients, and enabling us to use a higher learning rate.

However, what Xiong proposed is that we use Pre-LN: placing the normalization right before activations are inputted into the residual paths, and away from the main path.

Image  credit https://arxiv.org/pdf/2002.04745

Going back to our pipe analogy, what if when we divert fluid away into each residual path, we funnel it into a constant size pipe? Then, when it ends up reintroduced, even after all the changes in pressure or area across the pipe, it'll be on a somewhat similar scale to all the other residual paths that eventually get reintroduced? This allows the flow area of our main pipe to scale linearly with the introductions of each residual path, and we can attribute relatively equal contributions back into each residual path. 

This is the concept behind Pre-LN, which creates more stable training and clearer paths back to each sublayer. Further, it means warmup steps aren't as necessary anymore.

### RMS Norm vs Layer Norm

The main purpose of layer norm is to normalize across each token's vector across its features to zero center and unit variance. This helps with Internal Covariate Shift (as lower layers update their weights, each layer above keeps chasing a moving target) and keeps the bounds of the input relatively stable, promoting cleaner gradient flow and faster convergence. Further, learnable parameters shift and scale this normalized distribution, allowing us to further optimize the distribution passed into later layers.

*the layer norm equation*

$$
y = \frac{x - \mu}{\sqrt{\sigma^2 + \epsilon}} \odot \gamma + \beta
$$

Root Mean Square normalization (rms norm) removes the mean shifting part. Instead of zero centering the data then scaling, it divides by the vector's root mean square, its overall magnitude.

*the rms norm equation*

$$
y = \frac{x}{\sqrt{\frac{1}{n}\sum_{i=1}^{n} x_i^2 + \epsilon}} \odot \gamma
$$

Why is this better? It was empirically hemeasured to perform near the same as layer norm (as demonstrated by [Zhang & Sennrich]). Further, it removes one computation and one learnable parameter.  One argument is that keeping the mean preserves information the network can use. The counterargument is that an unnormalized mean is exactly what normalization is meant to remove. In practice it doesn't seem to matter. Zhang & Sennrich hypothesized that LayerNorm's benefit comes mostly from rescaling, and re-centering turns out to be unnecessary

In many models, this optimization often sits in the "might as well" category. It could be better, it could be worse. But for what we know, it doesn't perform any worse and saves a little bit of time. Time is money I guess, especially at the scale of modern compute.

### RoPE (Rotary Positional Embeddings)

First, let's consider why positional embeddings came to be. If I want to understand the sentence "I like dogs more than cats", its incredibly important to know whether the word "dog." came before "cats."

Before the transformer, iterative generation was primarily performed by Recurrent Neural Networks, where the outputs fed back into model. Hence, it was quite easy to determine placement relative to the next forward pass, since you can effectively "check" how many time steps ago it was.

Now comes the transformer model, and self-attention combined with causal attention masks means we can train many passes of generation all in parallel. But with self-attention, where you check how much each word contributes to your understanding, you can't add in the context of the placement anymore! It's all done in parallel.

In the transformer architecture, this was done with sinusoidal embeddings, where you overlay the embedding of the word with an input generated by a sinusoidal function of the token's position. Stacking a bunch of different functions, all cycling around, can create a unique overlay for each token. 

Now, you can know that know that "dogs" is at position 3, and "cats" is at position 6. But, lets say we've trained on this sentence, and now want to understand the same sentence, except its preceded by "bruh."

That "bruh" is a filler word, and it marginally changes our understanding, at least to our understanding of whether the speaker likes dogs more than cats. But now dog is at position 3 and cat is at position 7! We haven't trained on that.

Oftentimes, what matters more, is the relative positioning between words. While the sinusoidal positional embeddings do create unique masks that allow us to learn the absolute placement of tokens, they don't represent the *distance* between words, as the model sturggles to learn to subtract between the positions.

Rotary Positional Embeddings solves this by rotating each vector representation of the tokens Query and Key. At a defined frequency, each token's query and key representation will be rotated by an amount proportional to its absolute position. An interesting property, however, is if you take the dot product (like we do in Scaled Dot-Product Attention) of two vectors, each rotated by the same amount, their dot product is the same. The dot product between v1 and v2, rotated by 2 and 6 degrees respectively, is the same as the dot product as if they were rotated by 3 and 7 degrees respectively. The vectors rotated by the same one degree, and their position relative to eachother is the same.

### SwiGLU (Swish-Gated Linear Unit)

SwiGLU was introduced in Noam Shazeer's [paper](https://arxiv.org/abs/2002.05202) after being shown to empirically perform better than traditional ReLU feed-forward layers.

SwiGlu comprises of three components: the SiLU (Sigmoid Linear Unit) gate, the original linear projection "up" path, and the output projection. 

$$
\text{SwiGLU}(x) = W_{\text{down}}\left[\text{SiLU}(W_{\text{gate}}\,x) \odot (W_{\text{up}}\,x)\right]
$$

First, is the concept of a different kind of gate. ReLU gates inputs by whether they're positive or negative (negative inputs simply go to zero). However, this prevent's us to give a range of how much we want to accept each input, as it's either gated, or it's not. With the output of the sigmoid linear unit, multiplied element wise with the up path, we can let each element pass through a variable amount.

(Note: a SwiGLU does not pass the the up projection into the SiLU; rather, it projects the input, passes it into the SiLu which forms our gate, then applies the gate by multiplying it element wise)

Secondly, it uses a SiLU instead of a ReLU. While a ReLU cuts of the gradient once it reachs the negative territory, a SiLU promotes recovery as the gradient can never be exactly zero.

https://www.researchgate.net/figure/ReLU-and-SiLU-activation-function-curve_fig1_363232692

This creates three weight matrices (one for projection into the SiLU/Swish, one into the up path, and one to project back into the embedding dimension), compared to the two of the ReLU. Thankfully, it has been measured to perform better than a ReLU network when they have the same number of parameters (SwiGLU with a hidden dimension that is 2/3 that of the ReLU).

## Llama 2

Llama 2 was the first publically released model released by Meta, and it came with even more changes. Released after the hype of the Llama 1 leak, it broadened its use case outside of academia, and into consumer and commercial use.

### GQA

MHA vs MQA. what about inbetween?/


## Llama 3

The generation of focus. made it deeper

## Conclusion

llama is dope.