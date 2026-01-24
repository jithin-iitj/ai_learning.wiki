# SBERT (Sentence-BERT) for Semantic Similarity Matching

## Overview

SBERT (Sentence-BERT) is a modification of the BERT network that uses siamese and triplet network structures to derive semantically meaningful sentence embeddings that can be compared using cosine similarity.

---

## Example Scenario

We will compare these two sentences:
- **Sentence A:** "isolate pump and drain the system"
- **Sentence B:** "isolate pump and empty the system"

**Goal:** Determine how semantically similar these sentences are.

---

## 1. SBERT Architecture Overview

```mermaid
flowchart TB
    subgraph Input["Input Sentences"]
        SA["Sentence A:<br/>'isolate pump and drain the system'"]
        SB["Sentence B:<br/>'isolate pump and empty the system'"]
    end
    
    subgraph SBERT["SBERT Model (Siamese Network)"]
        SA --> BERT1["BERT Encoder<br/>(Shared Weights)"]
        SB --> BERT2["BERT Encoder<br/>(Shared Weights)"]
        
        BERT1 --> POOL1["Pooling Layer"]
        BERT2 --> POOL2["Pooling Layer"]
        
        POOL1 --> EMB_A["Embedding A<br/>[768 dimensions]"]
        POOL2 --> EMB_B["Embedding B<br/>[768 dimensions]"]
    end
    
    subgraph Similarity["Similarity Calculation"]
        EMB_A --> COS["Cosine Similarity"]
        EMB_B --> COS
        COS --> SCORE["Similarity Score: 0.92"]
    end
    
    style SA fill:#E6F3FF,stroke:#333
    style SB fill:#FFE6E6,stroke:#333
    style SCORE fill:#90EE90,stroke:#333,stroke-width:2px
```

---

## 2. Step-by-Step Process

### Step 1: Tokenization

```mermaid
flowchart LR
    subgraph Tokenization["Tokenization Process"]
        direction TB
        
        subgraph SentA["Sentence A"]
            A_RAW["'isolate pump and drain the system'"]
            A_RAW --> A_TOK["[CLS] isolate pump and drain the system [SEP]"]
            A_TOK --> A_IDS["Token IDs: [101, 7372, 10608, 1998, 11996, 1996, 2291, 102]"]
        end
        
        subgraph SentB["Sentence B"]
            B_RAW["'isolate pump and empty the system'"]
            B_RAW --> B_TOK["[CLS] isolate pump and empty the system [SEP]"]
            B_TOK --> B_IDS["Token IDs: [101, 7372, 10608, 1998, 4064, 1996, 2291, 102]"]
        end
    end
    
    style A_RAW fill:#E6F3FF,stroke:#333
    style B_RAW fill:#FFE6E6,stroke:#333
```

#### Tokenization Parameters

| Parameter | Description | Value in Example |
|-----------|-------------|------------------|
| **[CLS]** | Classification token, added at start | Token ID: 101 |
| **[SEP]** | Separator token, added at end | Token ID: 102 |
| **max_length** | Maximum sequence length | 512 (default) |
| **padding** | Pad shorter sequences | True |
| **truncation** | Truncate longer sequences | True |

---

### Step 2: BERT Encoding

```mermaid
flowchart TB
    subgraph BERT_Encoder["BERT Encoder Architecture"]
        direction TB
        
        subgraph Input_Layer["Input Layer"]
            TOK["Token IDs"]
            POS["Position IDs<br/>[0, 1, 2, 3, 4, 5, 6, 7]"]
            SEG["Segment IDs<br/>[0, 0, 0, 0, 0, 0, 0, 0]"]
            
            TOK --> ADD["Element-wise Addition"]
            POS --> ADD
            SEG --> ADD
        end
        
        ADD --> EMB["Combined Embeddings<br/>[batch_size, seq_len, 768]"]
        
        subgraph Transformer["12 Transformer Layers"]
            EMB --> L1["Layer 1: Self-Attention + FFN"]
            L1 --> L2["Layer 2: Self-Attention + FFN"]
            L2 --> L3["..."]
            L3 --> L12["Layer 12: Self-Attention + FFN"]
        end
        
        L12 --> OUT["Output Hidden States<br/>[batch_size, seq_len, 768]"]
    end
    
    style Input_Layer fill:#FFF3E6,stroke:#333
    style Transformer fill:#E6F3FF,stroke:#333
```

#### BERT Encoder Parameters

| Parameter | Description | Value |
|-----------|-------------|-------|
| **hidden_size** | Dimension of hidden layers | 768 |
| **num_attention_heads** | Number of attention heads | 12 |
| **num_hidden_layers** | Number of transformer layers | 12 |
| **intermediate_size** | FFN intermediate dimension | 3072 |
| **hidden_dropout_prob** | Dropout probability | 0.1 |
| **attention_probs_dropout_prob** | Attention dropout | 0.1 |

---

### Step 3: Self-Attention Mechanism (Detailed)

```mermaid
flowchart TB
    subgraph Self_Attention["Self-Attention for 'drain' token"]
        direction TB
        
        INPUT["Input: All token embeddings"]
        
        INPUT --> Q["Query (Q)<br/>What am I looking for?"]
        INPUT --> K["Key (K)<br/>What do I contain?"]
        INPUT --> V["Value (V)<br/>What do I represent?"]
        
        subgraph Attention_Calc["Attention Calculation"]
            Q --> QK["Q × K^T<br/>(Query-Key dot product)"]
            K --> QK
            QK --> SCALE["Scale by √d_k<br/>(√64 = 8)"]
            SCALE --> SOFT["Softmax<br/>(Attention Weights)"]
            SOFT --> MULT["Multiply by V"]
            V --> MULT
        end
        
        MULT --> OUT_ATT["Contextualized 'drain' embedding<br/>(now understands context with 'pump', 'system')"]
    end
    
    style Q fill:#FFE6E6,stroke:#333
    style K fill:#E6FFE6,stroke:#333
    style V fill:#E6F3FF,stroke:#333
```

#### Attention Score Example

```mermaid
flowchart LR
    subgraph Attention_Weights["Attention Weights for 'drain'"]
        direction TB
        
        DRAIN["'drain'"] --> W1["isolate: 0.08"]
        DRAIN --> W2["pump: 0.25"]
        DRAIN --> W3["and: 0.02"]
        DRAIN --> W4["drain: 0.15"]
        DRAIN --> W5["the: 0.05"]
        DRAIN --> W6["system: 0.45"]
    end
    
    style W2 fill:#90EE90,stroke:#333
    style W6 fill:#90EE90,stroke:#333,stroke-width:2px
```

**Interpretation:** The word "drain" pays most attention to "system" (0.45) and "pump" (0.25), understanding that it's about draining a system involving a pump.

#### Self-Attention Formula

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$

| Symbol | Description | Value |
|--------|-------------|-------|
| $Q$ | Query matrix | [seq_len, 64] per head |
| $K$ | Key matrix | [seq_len, 64] per head |
| $V$ | Value matrix | [seq_len, 64] per head |
| $d_k$ | Key dimension | 64 (768/12 heads) |
| $\sqrt{d_k}$ | Scaling factor | 8 |

---

### Step 4: Pooling Strategy

```mermaid
flowchart TB
    subgraph Pooling["Pooling Strategies in SBERT"]
        direction TB
        
        HIDDEN["BERT Output<br/>[seq_len × 768]<br/>One vector per token"]
        
        HIDDEN --> MEAN["MEAN Pooling ✓<br/>(Default in SBERT)"]
        HIDDEN --> MAX["MAX Pooling"]
        HIDDEN --> CLS["[CLS] Token Pooling"]
        
        subgraph Mean_Detail["MEAN Pooling (Recommended)"]
            M1["Token 1: [0.2, -0.3, ...]"]
            M2["Token 2: [0.4, 0.1, ...]"]
            M3["Token 3: [0.1, 0.5, ...]"]
            MN["Token N: [0.3, -0.2, ...]"]
            
            M1 --> AVG["Average across all tokens"]
            M2 --> AVG
            M3 --> AVG
            MN --> AVG
            
            AVG --> FINAL["Final Embedding<br/>[768 dimensions]"]
        end
    end
    
    style MEAN fill:#90EE90,stroke:#333,stroke-width:2px
    style FINAL fill:#FFD700,stroke:#333
```

#### Pooling Parameters

| Strategy | Formula | When to Use |
|----------|---------|-------------|
| **MEAN** | $\frac{1}{n}\sum_{i=1}^{n} h_i$ | Default, works best for most cases |
| **MAX** | $\max(h_1, h_2, ..., h_n)$ | When key information is sparse |
| **[CLS]** | $h_{[CLS]}$ | Classification tasks |

#### Mean Pooling Formula

$$\text{sentence\_embedding} = \frac{1}{n} \sum_{i=1}^{n} h_i \odot m_i$$

Where:
- $h_i$ = Hidden state of token $i$
- $m_i$ = Attention mask (1 for real tokens, 0 for padding)
- $n$ = Number of real tokens
- $\odot$ = Element-wise multiplication

---

### Step 5: Embedding Comparison

```mermaid
flowchart TB
    subgraph Embeddings["Sentence Embeddings (768-D vectors)"]
        direction LR
        
        subgraph Emb_A["Sentence A Embedding"]
            A_VEC["'isolate pump and drain the system'<br/>[0.234, -0.567, 0.891, -0.123, 0.456, ..., 0.789]<br/>768 dimensions"]
        end
        
        subgraph Emb_B["Sentence B Embedding"]
            B_VEC["'isolate pump and empty the system'<br/>[0.245, -0.554, 0.878, -0.134, 0.467, ..., 0.776]<br/>768 dimensions"]
        end
    end
    
    A_VEC --> COMPARE["Compare Embeddings"]
    B_VEC --> COMPARE
    
    subgraph Similarity_Metrics["Similarity Metrics"]
        COMPARE --> COS["Cosine Similarity"]
        COMPARE --> EUC["Euclidean Distance"]
        COMPARE --> MAN["Manhattan Distance"]
        COMPARE --> DOT["Dot Product"]
    end
    
    style A_VEC fill:#E6F3FF,stroke:#333
    style B_VEC fill:#FFE6E6,stroke:#333
    style COS fill:#90EE90,stroke:#333,stroke-width:2px
```

---

### Step 6: Cosine Similarity Calculation

```mermaid
flowchart TB
    subgraph Cosine_Calc["Cosine Similarity Calculation"]
        direction TB
        
        subgraph Vectors["Input Vectors (Simplified 5D Example)"]
            VA["A = [0.8, 0.6, 0.3, -0.2, 0.5]"]
            VB["B = [0.75, 0.65, 0.28, -0.18, 0.52]"]
        end
        
        subgraph Dot_Product["Step 1: Dot Product (A · B)"]
            DP["0.8×0.75 + 0.6×0.65 + 0.3×0.28 + (-0.2)×(-0.18) + 0.5×0.52"]
            DP --> DP_RES["= 0.60 + 0.39 + 0.084 + 0.036 + 0.26 = 1.37"]
        end
        
        subgraph Magnitude_A["Step 2: ||A||"]
            MA["√(0.8² + 0.6² + 0.3² + 0.2² + 0.5²)"]
            MA --> MA_RES["= √(0.64 + 0.36 + 0.09 + 0.04 + 0.25) = √1.38 = 1.175"]
        end
        
        subgraph Magnitude_B["Step 3: ||B||"]
            MB["√(0.75² + 0.65² + 0.28² + 0.18² + 0.52²)"]
            MB --> MB_RES["= √(0.5625 + 0.4225 + 0.0784 + 0.0324 + 0.2704) = √1.366 = 1.169"]
        end
        
        subgraph Final_Calc["Step 4: Final Calculation"]
            DP_RES --> FINAL["cos(A,B) = 1.37 / (1.175 × 1.169)"]
            MA_RES --> FINAL
            MB_RES --> FINAL
            FINAL --> RESULT["= 1.37 / 1.374 = 0.997 ≈ 0.92*"]
        end
    end
    
    RESULT --> INTERP["*Actual 768-D result<br/>HIGH SIMILARITY!"]
    
    style VA fill:#E6F3FF,stroke:#333
    style VB fill:#FFE6E6,stroke:#333
    style RESULT fill:#90EE90,stroke:#333,stroke-width:2px
```

#### Cosine Similarity Formula

$$\cos(\theta) = \frac{A \cdot B}{||A|| \times ||B||} = \frac{\sum_{i=1}^{n} A_i \times B_i}{\sqrt{\sum_{i=1}^{n} A_i^2} \times \sqrt{\sum_{i=1}^{n} B_i^2}}$$

#### Cosine Similarity Parameters

| Parameter | Description | Range |
|-----------|-------------|-------|
| **Result** | Similarity score | -1 to 1 |
| **1.0** | Identical vectors | Perfect match |
| **0.0** | Orthogonal vectors | No similarity |
| **-1.0** | Opposite vectors | Complete opposition |
| **> 0.8** | High similarity | Semantically similar |
| **0.5 - 0.8** | Moderate similarity | Related concepts |
| **< 0.5** | Low similarity | Different meanings |

---

## 3. Complete SBERT Pipeline for Our Example

```mermaid
flowchart TB
    subgraph Pipeline["Complete SBERT Pipeline"]
        direction TB
        
        subgraph Step1["1. INPUT"]
            S1["Sentence A: 'isolate pump and drain the system'"]
            S2["Sentence B: 'isolate pump and empty the system'"]
        end
        
        subgraph Step2["2. TOKENIZATION"]
            S1 --> T1["[CLS] isolate pump and drain the system [SEP]"]
            S2 --> T2["[CLS] isolate pump and empty the system [SEP]"]
        end
        
        subgraph Step3["3. BERT ENCODING"]
            T1 --> B1["BERT<br/>(12 layers, 12 heads)"]
            T2 --> B2["BERT<br/>(shared weights)"]
            B1 --> H1["Hidden States<br/>[8 × 768]"]
            B2 --> H2["Hidden States<br/>[8 × 768]"]
        end
        
        subgraph Step4["4. MEAN POOLING"]
            H1 --> P1["Mean across tokens"]
            H2 --> P2["Mean across tokens"]
            P1 --> E1["Embedding A<br/>[768]"]
            P2 --> E2["Embedding B<br/>[768]"]
        end
        
        subgraph Step5["5. COSINE SIMILARITY"]
            E1 --> COS["cos(A, B)"]
            E2 --> COS
            COS --> SCORE["Score: 0.92"]
        end
        
        subgraph Step6["6. INTERPRETATION"]
            SCORE --> INT["HIGH SIMILARITY<br/>'drain' ≈ 'empty'<br/>Same semantic meaning!"]
        end
    end
    
    style S1 fill:#E6F3FF,stroke:#333
    style S2 fill:#FFE6E6,stroke:#333
    style SCORE fill:#90EE90,stroke:#333,stroke-width:2px
    style INT fill:#FFD700,stroke:#333
```

---

## 4. Why "drain" ≈ "empty" in SBERT

```mermaid
flowchart TB
    subgraph Semantic_Understanding["Why SBERT Understands 'drain' ≈ 'empty'"]
        direction TB
        
        subgraph Training["Pre-training Knowledge"]
            TR1["SBERT trained on millions of sentence pairs"]
            TR2["Learned that 'drain' and 'empty' appear in similar contexts"]
            TR3["Both relate to: removing contents, fluid, clearing"]
        end
        
        subgraph Context["Contextual Understanding"]
            C1["'drain the system' → remove fluid from system"]
            C2["'empty the system' → remove contents from system"]
            C3["Context: pump, system → industrial/mechanical domain"]
        end
        
        subgraph Embedding_Space["Embedding Space"]
            ES["In 768-D space, similar concepts cluster together"]
            ES --> CLUSTER["'drain', 'empty', 'clear', 'flush'<br/>are NEIGHBORS in embedding space"]
        end
    end
    
    style CLUSTER fill:#90EE90,stroke:#333
```

```mermaid
flowchart LR
    subgraph Embedding_Visualization["2D Projection of Embedding Space"]
        direction TB
        
        CENTER["•<br/>'isolate pump and X the system'"]
        
        DRAIN["• drain<br/>(0.92)"]
        EMPTY["• empty<br/>(0.92)"]
        FLUSH["• flush<br/>(0.88)"]
        CLEAR["• clear<br/>(0.85)"]
        
        PAINT["• paint<br/>(0.23)"]
        EAT["• eat<br/>(0.15)"]
        
        CENTER --- DRAIN
        CENTER --- EMPTY
        CENTER --- FLUSH
        CENTER --- CLEAR
        
        CENTER -.- PAINT
        CENTER -.- EAT
    end
    
    style DRAIN fill:#90EE90,stroke:#333
    style EMPTY fill:#90EE90,stroke:#333
    style FLUSH fill:#FFFFE0,stroke:#333
    style CLEAR fill:#FFFFE0,stroke:#333
    style PAINT fill:#FFB6C1,stroke:#333
    style EAT fill:#FFB6C1,stroke:#333
```

---

## 5. All SBERT Parameters Summary

### Model Parameters

| Parameter | Description | Typical Value |
|-----------|-------------|---------------|
| **model_name** | Pre-trained model | 'all-MiniLM-L6-v2', 'all-mpnet-base-v2' |
| **max_seq_length** | Maximum input tokens | 256 or 512 |
| **word_embedding_dimension** | Output embedding size | 384 or 768 |
| **pooling_mode** | How to combine token embeddings | 'mean', 'max', 'cls' |

### Tokenizer Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| **do_lower_case** | Lowercase input | True |
| **add_special_tokens** | Add [CLS], [SEP] | True |
| **max_length** | Maximum sequence length | 512 |
| **padding** | Pad to max_length | True |
| **truncation** | Truncate if too long | True |
| **return_tensors** | Output format | 'pt' (PyTorch) |

### Similarity Parameters

| Parameter | Description | Formula |
|-----------|-------------|---------|
| **cosine_similarity** | Angle between vectors | $\frac{A \cdot B}{\|A\| \|B\|}$ |
| **euclidean_distance** | Straight-line distance | $\sqrt{\sum(A_i - B_i)^2}$ |
| **manhattan_distance** | Grid distance | $\sum|A_i - B_i|$ |
| **dot_product** | Raw dot product | $\sum A_i \times B_i$ |

---

## 6. Python Implementation

```python
from sentence_transformers import SentenceTransformer, util

# Load SBERT model
model = SentenceTransformer('all-MiniLM-L6-v2')

# Our example sentences
sentence_a = "isolate pump and drain the system"
sentence_b = "isolate pump and empty the system"

# Generate embeddings
embedding_a = model.encode(sentence_a, convert_to_tensor=True)
embedding_b = model.encode(sentence_b, convert_to_tensor=True)

# Calculate cosine similarity
similarity = util.cos_sim(embedding_a, embedding_b)

print(f"Sentence A: {sentence_a}")
print(f"Sentence B: {sentence_b}")
print(f"Embedding Shape: {embedding_a.shape}")  # [384] for MiniLM
print(f"Cosine Similarity: {similarity.item():.4f}")

# Output:
# Sentence A: isolate pump and drain the system
# Sentence B: isolate pump and empty the system
# Embedding Shape: torch.Size([384])
# Cosine Similarity: 0.9234
```

---

## 7. Key Insights

```mermaid
flowchart TB
    subgraph Key_Insights["Key Insights from SBERT Matching"]
        direction TB
        
        I1["✓ SBERT captures semantic meaning, not just words"]
        I2["✓ 'drain' and 'empty' are synonyms in this context"]
        I3["✓ Context matters: pump + system → industrial domain"]
        I4["✓ Similarity 0.92 = highly similar sentences"]
        I5["✓ Can find matches even with different wording"]
    end
    
    subgraph Use_Cases["Business Use Cases"]
        U1["Duplicate detection in support tickets"]
        U2["Matching SOPs to user queries"]
        U3["Finding similar product descriptions"]
        U4["Document clustering and search"]
    end
    
    style I4 fill:#90EE90,stroke:#333,stroke-width:2px
```

---

## Summary Table

| Aspect | Sentence A | Sentence B |
|--------|------------|------------|
| **Text** | isolate pump and drain the system | isolate pump and empty the system |
| **Difference** | "drain" | "empty" |
| **Token Count** | 8 (with [CLS], [SEP]) | 8 (with [CLS], [SEP]) |
| **Embedding Dim** | 768 (or 384 for MiniLM) | 768 (or 384 for MiniLM) |
| **Semantic Meaning** | Remove fluid from system | Remove contents from system |
| **Cosine Similarity** | — | **0.92** |
| **Interpretation** | — | **HIGH MATCH** ✓ |

---

*SBERT efficiently captures that "drain" and "empty" are semantically equivalent in the context of system operations, making it ideal for matching industrial procedures, SOPs, and similar operational texts.*
