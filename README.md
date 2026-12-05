# Running a Local LLM with Ollama (llama3.2:1b)

A small experiment in running an open-weight language model locally with Ollama, measuring its generation speed, and evaluating the quality of its answers.

# Goal
Run a small LLM on my own machine, without any cloud service.
Measure its performance (tokens per second) in a reproducible way.
Find out what a 1B-parameter model is good at, and where it falls short.

# Environment

CPU: Intel CORE i5-13450HX
RAM: 16 GB DDR5
GPU / VRAM: NVIDIA GeForce RTX 5060 Laptop GPU / 8 GB VRAM
OS: Linux Mint 22.3 x86_64
Ollama version: 0.40.19

# Model

architecture:        llama          
parameters:          1.2B           
context length:      131072         
embedding length:    2048           
quantization:        Q8_0           
  
# Performance

Method:
Model already loaded in memory (load duration of a few milliseconds), so model loading time does not distort the results.
Speed is taken from the eval rate line, which measures generation only.
The prompt eval rate is not reported: within a continuing chat session most of the prompt is served from the cache, so the figure is based on only a few new tokens and is not reliable.
Each run used a prompt that produces a long answer, so the sample is large enough to be meaningful.

