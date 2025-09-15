# Automated Unit Test Case Generation

This project demonstrates how large language models can be applied to the problem of automatically generating JUnit test cases for Java programs. The goal is to reduce the manual effort required in writing tests, while producing code that is both compilable and readable. The work builds on transformer-based models such as CodeT5, PLBART, and CodeLlama, with additional techniques including quantization (QLoRA), retrieval-augmented generation (RAG), and targeted training on assert statements.

---

## Motivation

Unit testing is one of the foundations of reliable software engineering, but it is also one of the most resource-intensive parts of the development cycle. Even when frameworks like JUnit make the process systematic, developers spend hours writing boilerplate test cases. Automated test case generation has been studied for many years, but past approaches often lacked readability, struggled with missing dependencies, or focused too narrowly on code coverage.

Our approach is to leverage recent advances in large language models. By fine-tuning on datasets of Java code and tests, and by augmenting model inputs with repository context, we are able to generate test suites that look much closer to what a human developer would write. We also pay special attention to assertions, which are critical to the usefulness of a test but are often mishandled by automated systems.

---

## Approach

The pipeline begins with a pre-trained language model, which is fine-tuned on large datasets mapping Java methods to their associated test cases. CodeLlama emerged as the most promising base model because of its larger context window and strong instruction-following capabilities. To make fine-tuning feasible on modest hardware, we rely on QLoRA, a 4-bit quantization method that dramatically reduces memory requirements.

Context plays an important role. Many methods cannot be tested in isolation because they depend on other parts of the repository. To address this, we built a retrieval-augmented generation system. Source code from a repository is embedded using models such as CodeBERT or UniXcoder, indexed in Pinecone, and then relevant snippets are retrieved at inference time. These additional pieces of context are appended to the focal method, giving the model the information it needs to generate complete, compilable tests.

Assertions are improved by introducing a secondary adapter trained specifically on assert statements. In addition, we post-process generated files with GPT-3.5 to correct syntax errors and ensure the resulting test files compile cleanly.

---

## Experiments and Results

We evaluated the system in several stages. On HumanEval (converted to Java), the fine-tuned CodeLlama produced 397 test cases across 91 problems, of which 47.55% were correct and compilable. This compares to 22% for CodeT5 and 39% for the base, unfine-tuned CodeLlama. On Defects4j repositories such as `commons-csv` and `commons-jxpath`, we used CodeBLEU to compare generated test cases against developer-written ones. Adding retrieval context significantly improved both correctness and similarity scores.

These results show that fine-tuning with QLoRA, combined with retrieval augmentation, leads to test cases that are more accurate, more readable, and closer in style to real-world developer code.

---

## Implementation

The repository includes several components. The file `base_models_inferencing.py` contains examples of generating tests using CodeT5 and CodeLlama. Quantized loading and training are demonstrated in `bnb_4bit_integration.py`. Fine-tuning of Llama-2 using QLoRA is shown in `llama_2_fine_tuning_using_qlora.py`. The two RAG pipelines, one using SentenceTransformer embeddings and the other using CodeBERT, are implemented in `rag_codellama_pro.py` and `rag_codellama_pro_codebert.py`. Finally, `codebertembeddings.py` provides a visualization of code embeddings using t-SNE.

All experiments were run on Google Colab Pro with a T4 GPU and 32 GB of RAM. Datasets used include Methods2Test, Defects4j, ATLAS, and HumanEval (converted).

---

## Installation and Usage

To get started, clone the repository and install the dependencies listed in `requirements.txt`. For quantized models, make sure you also install `bitsandbytes`, `accelerate`, `transformers`, and `peft`.

```bash
git clone <your-repo-url>
cd Automated-Unit-Test-Generation
pip install -r requirements.txt
```

You can run simple inference with:

```bash
python base_models_inferencing.py
```

For quantized models:

```bash
python bnb_4bit_integration.py
```

To fine-tune Llama-2 with QLoRA:

```bash
python llama_2_fine_tuning_using_qlora.py
```

And to use the retrieval-augmented generation pipelines:

```bash
python rag_codellama_pro.py
# or
python rag_codellama_pro_codebert.py
```

---

## Future Directions

There are several natural next steps for this work. Extending beyond Java to languages such as Python and C++ would make the system more widely applicable. Adding static analysis could help validate generated tests beyond compilation. Improving retrieval strategies would make RAG pipelines more efficient. Finally, integrating the tool into CI/CD pipelines could allow missing tests to be generated automatically during pull requests.

---

## Authors

Chirag Bheemaiah Palanganda Karumbaiah  
Mukund Logasundar  
Harshitaa Yarramsetti  
