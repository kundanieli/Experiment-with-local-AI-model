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
4. Settings: temperature 0, seed 42, max 400 tokens, so every run generates the same text.
5. Context cleared with /clear before each run.
6. 5 measured runs. 
7. Averages calculated

Prompts used:

1. "Write a 300-word overview of Lake Balaton."	  >>> Long English text generation: produced an ok essay, factually correct
2. "Write a python code that adds 2 numbers"	    >>> Short code generation: the code works
3. "Adj meg egy szimpla palacsinta receptet"	    >>> Hungarian-language prompt (simple pancake recipe): incoherent answers

<img width="1232" height="646" alt="image" src="https://github.com/user-attachments/assets/828fed4b-60d2-44ed-a689-b8753415fc32" />





