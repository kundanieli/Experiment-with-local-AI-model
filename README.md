# Tapasztalatok a "llama3.2:1b" 1 milliárd paraméteres AI modell lokális futtatásáról

1. Modell: llama3.2:1b
2. PC: NVIDIA GeForce RTX 5060, 16 GB DDR5 RAM, Intel Core i5 13450-HX


Tapasztalatok: 

a modell tökéletes szimpla és gyors python scriptelésre, helyesírási hibákkal is megérti a user kérését, gyorsan generál használható kódot

1. Működő Tic-Tac-Toe játékot generált első próbálkozásra

Script: >>> write a python script that makes a tic tak toe

total duration:       4.700698513s
load duration:        2.827861ms
prompt eval count:    224 token(s)
prompt eval cached:   204 token(s)
prompt eval duration: 29.298ms
prompt eval rate:     682.64 tokens/s
eval count:           616 token(s)
eval duration:        4.663088s
eval rate:            132.10 tokens/s
