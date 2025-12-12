# High_Level_Diagram
The big picture


AI (Artificial Intelligence)
│
├── 1. MACHINE LEARNING (ML)
│       ├── Learns patterns from DATA
│       ├── Uses:
│       │     • Regression
│       │     • Classification
│       │     • Decision Trees / Random Forest
│       │     • SVM
│       └── No deep “neuron layers”, simple math models
│
├── 2. DEEP LEARNING (DL)
│       ├── Uses Neural Networks (NN)
│       ├── Structure:
│       │     Input Layer → Hidden Layers → Output Layer
│       ├── Learns:
│       │     • Images (Computer Vision)
│       │     • Speech
│       │     • Text sequences (using RNN/LSTM)
│       └── Needs lots of data + GPU
│
└── 3. TRANSFORMERS (special Deep Learning model)
        ├── Replaced RNN/LSTM
        ├── Based on two core ideas:
        │      (A) **Embeddings** → converts words to numbers
        │      (B) **Attention** → focus on relevant words
        ├── Components:
        │      • Encoder
        │      • Decoder
        │      • Self-Attention Heads
        │      • Multi-Head Attention
        │      • Feed Forward layers
        ├── Trains on massive text (web, books, code)
        └── Forms the foundation of LLMs

LLM (Large Language Models)—built on Transformers
│
├── Examples:
│      • GPT-4, GPT-5
│      • Llama 3
│      • Google PaLM
│      • Mistral, Claude
│
├── They add:
│      • Billion+ parameters
│      • Tokenization
│      • Embedding layers
│      • Stacked transformer blocks (48–120+ layers)
│      • Self-supervised training
│      • RLHF (Reinforcement Learning with Human Feedback)
│
└── Capabilities:
       • Text generation
       • Reasoning
       • Code generation
       • Question answering
       • Writing, summarizing, chat
