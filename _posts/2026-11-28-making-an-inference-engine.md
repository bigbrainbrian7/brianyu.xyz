---
title:  "Bad Llama: Reaching Efficient Local LLM Inference"
date:   2026-11-28
categories: LLM Inference


description: What I've learned from optimizing llm inference on cpu
---

It's been a quite a few months since I got interested in Large Language Models (LLMs), ever since I followed that one Andrej Karpathy "GPT-2 from scratch video". Since then, I can't even count how many posts I've read seen online about running llms on consumer hardware, whether it's a really impressive benchmark coming from a low-weight model or some r/LocalLlama techie yelling about how you NEED to drop 100k on two macs.  

As much as I believe that spending your entire life savings on local hardware is not necessary, there might be some truth hidden underneath. Local models have become really powerful, and can handle many of the everyday (including coding) tasks. So, I wanted to learn about inference engines, the software that runs LLMs, in hopes that I can gain more perspective on running them locally.

Inspired by Andrej's [llama2.c](https://github.com/karpathy/llama2.c)

## What's the goal, exactly?
Build a inference engine and optimize it on my local hardware (Lenovo Legion Pro 5 Gen 8 | Intel i9-13900HX | RTX 4060).

What I don't do: gpu support (in the next post!), non llama3-architectures, multi-batch inference.

## Background

First, I needed to do a little bit of research so that I could 1. actually build the engine 2. determine what's important to takeaway 3. understand why the project actually matters. I'll also establish some terminology and concepts that we'll frequently return to.

You'll need to understand the transformer architecture, which I won't cover here. Thankfully, there's a bunch of great articles about it, like [here](https://www.ibm.com/think/topics/transformer-model)!

### LLama Model Architecture

This project was optimized on the Llama 3 tinystories model. What even is Llama though? 

Llama typically means, or in some way references, Meta's family of LLMs. First released in 2023, LLaMA (Large Language Model Meta AI) provided competition to proprietary models, garnered interest around open weight models, and gave a powerful locally hostable alternative. llama.cpp, the most popular inference engine for local hosting, was built specifically to serve the original Llama models right after release. Even though its now outgrown this specific model family, it still goes to show how impactful Llama models have been.

There's a few differences from the Llama 3 model I'm optimizing for to the model shown in [Attention is All You Need](https://arxiv.org/abs/1706.03762) (the paper that introduces the transformer architecture). Though I won't go into them in depth here, you can read about them in my [other post]({% post_url 2026-11-28-the-llama-architecture %}).

### Local vs Production

While inference engine = inference engine, the prioritizations of local inference engines like llama.cpp differ quite significantly than production inference engines such as vLLM. 

Local engines prioritize single-stream token throughput and low memory footprint, as consumer hardware simply does not have the same specs as industry. How can we get this one model to serve as fast as possible in this laptop thats probably not made for it? Further, llama.cpp doesn't have many dependencies, making sure that you don't have to figure out a way to clear out another 100 GBs.

In contrast, production engines serve LLMs to millions of people. The prioritization is ensuring your hardware is constantly in use, that your reusing as much data as possible, serving requests concurrently and fairly, and making sure it stays available and reliable. Who cares if you're using massive PyTorch and CUDA libraries? If it's the most optimal solution, then the variable costs across billions of dollars of hardware will easily outweigh those costs. 

In summary, local engines have minimal dependencies and prioritize single-user latency. Production engines have large dependencies and optimize system throughput.

4. implementation raw

5. threading
sub: intro
sub: how many threads to run? not all threads are the same
simd
sub: intro
sub: compiler nuances
sub: implementation

6. conclusion + whats next

next post:
gpu



cuda + nvidia tools
sub. cuda
sub. nvidia toolkit
sub. writing the kernels

decode / prefill, local considerations, memory bound
sub. inefficiency in cache
sub. moving sampling onto gpu (not always possible. for model, very important, since massive tokensize, weight matrix is massive)

fused kernels

overlapped scheduling

cuda graphs


