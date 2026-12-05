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
1. Model already loaded in memory (load duration of a few milliseconds), so model loading time does not distort the results.
2. Speed is taken from the "eval rate" line, which measures generation only.
3. Prompt (identical for every run): "Write a 300-word overview of Lake Balaton."
4. Settings: temperature 0, seed 42, max 400 tokens, so every run generates the same text.
5. Context cleared with /clear before each run.
6. 5 measured runs. 
7. Averages calculated:

<img width="1230" height="138" alt="Screenshot from 2026-12-05 19-00-56" src="https://github.com/user-attachments/assets/246f6c4d-c21b-407e-9cb8-a1cca7b70bfb" />

# Observations
Generation speed was stable at about 135 tokens/s (range 134-138, standard deviation ~1.5, roughly 1%).
With temperature 0 and a fixed seed, all five runs generated exactly 325 tokens, confirming the runs were repeatable and directly comparable.
The answer ended naturally before the 400-token cap, so the cap did not affect the results.k


