# Generative AI Assignment 5

This repository contains Assignment 5 for Generative AI.

## Topic

Fine-tuning Qwen2-VL for document image to structured Markdown conversion.

## Notebook

- `22F_8763_22P_9232_A5.ipynb`

## Summary

The notebook fine-tunes the `Qwen/Qwen2-VL-2B-Instruct` vision-language model using LoRA and 4-bit quantization. The model takes a document image as input and generates structured Markdown output, including headings, paragraphs, tables, and equations.

## Main Steps

- Install required libraries
- Load and clean the JSONL dataset
- Remove corrupted image files
- Format examples into Qwen chat format
- Split data into training and validation sets
- Load Qwen2-VL with 4-bit quantization
- Apply LoRA fine-tuning
- Train using Hugging Face Trainer
- Plot training and validation loss
- Evaluate with ROUGE scores
- Save and zip the trained adapter
