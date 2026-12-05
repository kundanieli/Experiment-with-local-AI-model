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

# Conclusions

Suitable for (based on my tests):

Short to medium English text about well-known topics (the Lake Balaton overview was correct).
Very simple code snippets (the "add two numbers" function ran correctly).
Fast local experimentation: about 135 tokens/s generation speed, with very consistent results (standard deviation ~1%).
Offline use, since everything runs on my own machine without any cloud service.

Not suitable for:

Hungarian. The model produced incoherent answers to a simple Hungarian prompt, and the output hit the 400-token cap without finishing. Hungarian is not among the officially supported languages of Llama 3.2.

Not tested, so no claims made:

Arithmetic and multi-step reasoning.
Hallucination on obscure or non-existent topics.
Complex code, long documents and following exact formatting instructions (e.g. a precise word count).
Other non-English languages.

Trade-off between speed and quality:

Speed was nearly the same for all prompts (132-136 tokens/s), even when the answer was useless. Generation speed says nothing about answer quality, so both always need to be measured separately.
A 1B model is very fast and cheap to run, but its language coverage is narrow. For anything beyond simple English tasks, a larger model (e.g. llama3.2:3b) is the next thing to test.

Problems I ran into:

My first measurements were unreliable: a short sample, and cached prompt tokens inflated the prompt eval rate. I redid them with fixed settings (temperature 0, seed 42), /clear before each run, a warm-up run and 5 measured runs.
pip install was blocked by Ubuntu's "externally managed environment" protection, so I measured manually with ollama run --verbose instead of using a script.
The Hungarian prompt gave incoherent answers, so only 2 runs were measured for it.





