---
layout : page
title: Next token prediction
date : 2026-12-06
---
<style>
  html {
    background: #ffffff no-repeat center center fixed;
    background-size: cover;
  }
  #bg-image {
    display: none; /* Hide video on this page */
  }
  .body-css {
    color: black; /* Set default text color for body for this page only */
  }
  a { color: blue; }
  a:hover { color: red; }

  pre, code {
      color: #FF0099;
  }

</style>



**How next-word prediction evolved from counting word pairs, to step-by-step Recurrent Neural Networks, to Transformers and the AI tools people use every day**

Every modern large language model starts out at step zero as nothing more than giant grids of decimal numbers stored in computer memory formats like BF16 or FP8, sampled randomly around zero. At that exact moment before training starts, the model knows nothing about language, grammar, facts, or meaning. Every token ID in its vocabulary of roughly 100,000 to 250,000 tokens is assigned an arbitrary list of random numbers, so related words like "king" and "queen" have nothing in common numerically, and the model does not even know "apple" is a noun. When you feed it a sequence of token IDs and ask it to predict the probability of the next token, it outputs flat, uniform noise across the entire vocabulary, starting out with a cross-entropy loss right around the natural logarithm of the vocabulary size, roughly 11.5 to 12.5.

To appreciate why modern AI models are built this way, it helps to trace the exact engineering progression of how computers learned to predict the next word: starting with n-grams, moving to Recurrent Neural Networks (RNNs), and finally arriving at Transformers.

In the earliest statistical approach, count-based n-gram models, there were no embeddings, no vectors, and no neural networks at all. Every token was treated purely as an atomic symbol or index in a dictionary list. To predict the next word, an n-gram model looked at a fixed, static window of just the previous one, two, or three words and counted how often sequences appeared in a text corpus. In a bigram model, you compute the conditional probability of a word $$w_t$$ given the immediately preceding word $$w_{t-1}$$ by dividing how often that exact pair appears by how often $$w_{t-1}$$ appears followed by any word:

$$P(w_t \mid w_{t-1}) = \frac{\text{Count}(w_{t-1}, w_t)}{\sum_{w'} \text{Count}(w_{t-1}, w')}$$

If you evaluate this n-gram model on a real sentence like "The cat sat on the mat," you measure how surprised the model is by each actual next word using negative log-likelihood loss. For each actual next token in the sequence, you take the probability $$p_t$$ the model assigned to it and compute $$-\ln(p_t)$$. Suppose across the five predicted words ("cat", "sat", "on", "the", "mat"), the model assigns probabilities of 0.8, 0.6, 0.9, 0.7, and 0.5. Taking $$-\ln$$ of each gives roughly 0.2231, 0.5108, 0.1054, 0.3567, and 0.6931. Summing those five numbers gives 1.8891, and dividing by 5 gives an average loss of 0.3778. From that average loss, you also get perplexity, which is simply $$e$$ raised to the average loss:

$$\text{Perplexity} = e^{\text{Loss}}$$

With a loss of 0.3778, perplexity is $$e^{0.3778} \approx 1.46$$, meaning the model is effectively narrowing each guess down to fewer than two likely options. By contrast, when a brand-new model guesses uniformly across 100,000 tokens at step zero, its loss is $$\ln(100{,}000) \approx 11.51$$, and its perplexity is $$e^{11.51} = 100{,}000$$, meaning it is completely split across all 100,000 choices.

Count-based n-grams hit two massive walls. First, because words were just discrete symbols with no numerical geometry, seeing "the cat sat" taught the model nothing about "the dog sat" unless that exact pair also appeared in the counts. Second, the context window was rigid and tiny—two or three words—because tracking counts for ten-word combinations explodes into trillions of mostly empty table entries.

That brings us to the next major step: Recurrent Neural Networks (RNNs), along with variants like LSTMs and GRUs. RNNs solved the discrete symbol problem by introducing learned word embeddings, mapping every token ID to a dense list of real numbers $$\mathbf{e}_t \in \mathbb{R}^d$$ so words used in similar ways ended up with similar numerical coordinates. Instead of counting word pairs, an RNN processed a sentence sequentially, one word at a time, maintaining a single rolling hidden state vector $$\mathbf{h}_t \in \mathbb{R}^d$$ that acted as its running summary of everything read so far. At each step $$t$$, the RNN took the new word's embedding $$\mathbf{e}_t$$ and the previous hidden state $$\mathbf{h}_{t-1}$$, multiplied both by weight matrices, added them, and passed them through a non-linear activation function to produce the updated hidden state $$\mathbf{h}_t$$:

$$\mathbf{h}_t = \tanh(\mathbf{W}_h \mathbf{h}_{t-1} + \mathbf{W}_x \mathbf{e}_t + \mathbf{b})$$

<img width="2816" height="1536" alt="image" src="https://github.com/user-attachments/assets/8a9388a5-f0c2-49ba-a3f0-d01fa32a7d20" />


While RNNs were a huge leap over n-grams because they used embeddings and could theoretically carry context forward beyond three words, they still had major structural weaknesses. Because the entire history of a sentence had to be squeezed step-by-step through one fixed-size vector $$\mathbf{h}_t$$, information from early words gradually faded or got overwritten as new words arrived. Even more importantly, an RNN did not have direct, simultaneous access to the whole sentence at once, and it had no attention mechanism to selectively look back and weigh specific earlier words differently depending on what the current word needed. Plus, because step 10 had to wait for step 9 to finish, training RNNs on massive datasets was slow to parallelize.

In 2017, the Transformer architecture solved these bottlenecks by removing recurrence entirely and replacing it with self-attention over all tokens at once. Instead of forcing a single hidden state vector to carry the whole past one step at a time, a Transformer keeps the vector for every token in the sequence side by side, adds positional information so the model knows word order, and lets every token look directly back at all previous tokens simultaneously—while masking out future tokens so it cannot cheat during next-word prediction.

<img src="image_agent_tag_2790784846083848240" alt="Diagram of the query, key, and value projections and scaled dot-product self-attention mechanism" />

Inside each Transformer self-attention layer, every token's vector is multiplied by three learned weight matrices to produce a query vector (what information this token is looking for), a key vector (what information this token advertises), and a value vector (the actual numerical content this token carries). To figure out how much attention the current token should pay to each earlier token, the model computes dot products between the current token's query and every earlier token's key, scales those scores, and runs them through a softmax function so they become positive attention weights that sum to 1. It then multiplies each earlier token's value vector by its attention weight and adds them up to produce an intermediate attention output vector. That vector is added back to the token's original vector via a residual connection, normalized, and passed through a two-layer feed-forward network (which projects the numbers into a wider dimension, applies a smooth non-linear activation, and projects them back) with another residual connection. A full Transformer stacks dozens of these self-attention and feed-forward layers on top of each other, refining the token representations until the final layer outputs a rich contextual vector $$\mathbf{h}_t \in \mathbb{R}^d$$ at each position.

To actually predict the next token from that final vector $$\mathbf{h}_t$$, the Transformer multiplies $$\mathbf{h}_t$$ by an unembedding matrix $$\mathbf{W}_{\text{out}}$$ (plus optional bias) to produce one raw score for every token in the vocabulary. Those raw scores are called logits. Logits are unconstrained real numbers—they can be negative, zero, or positive, and they do not sum to 1. A final softmax layer turns those logits $$z_i$$ into a valid probability distribution across all $$V$$ tokens in the vocabulary by exponentiating each logit and dividing by the total sum:

$$p_i = \frac{e^{z_i}}{\sum_{j=1}^{V} e^{z_j}}$$

Once softmax outputs those probabilities, the model calculates the exact same negative log-likelihood (cross-entropy) loss $$-\ln(p_t)$$ on the actual next token that we saw in the n-gram example. Using $$-\ln(p)$$ is mathematically crucial for three reasons: multiplying thousands of small probabilities across long texts would underflow to zero in computer floating-point math whereas logarithms turn multiplication into safe addition; $$-\ln(p)$$ spikes steeply when the model gives near-zero probability to the correct word so the model gets a strong correction signal; and when $$-\ln$$ meets the $$e^z$$ inside softmax, the calculus simplifies cleanly so the gradient on each logit is just predicted probability minus the true answer (1 for the right word, 0 for all others).

Unlike count-based n-grams where you just tally frequencies, in a Transformer that single scalar loss drives backpropagation and gradient descent across the entire network. Every time the model processes a batch of text, gradients flow backward from the loss through the softmax and logits, through every feed-forward layer, attention matrix, and residual path, all the way back to update the input token embedding matrix itself. Over trillions of tokens—roughly $$20N$$ tokens for compute-optimal training of a model with $$N$$ parameters under Chinchilla scaling laws, and often $$100N$$ or more in modern runs so smaller models run faster and cheaper during deployment—those tiny gradient nudges organize random step-zero matrices into deep linguistic circuits like induction heads that generalize far beyond memorized word pairs.

All of this math shows up directly in the everyday tools people use right now. When you adjust the "temperature" slider in an AI playground or coding tool, you are literally dividing the raw logits by a number right before the final softmax—lowering temperature makes the highest-scoring token dominate near 100% probability for predictable answers, while raising temperature flattens the probabilities so less obvious words get chosen for creative brainstorming. When engineers build structured data extractors or JSON-mode APIs that guarantee valid code or database queries, they inspect the logits at every step and manually set the logits of invalid syntax tokens to $$-\infty$$ before softmax so those tokens get zero probability. When your IDE autocompletes a line of Python or SQL, it is running a forward pass over your open file with self-attention attending directly to variable names defined fifty lines earlier—something an n-gram could never reach and an RNN would easily forget. Even modern search and recommendation engines tap into the learned embedding matrices and hidden states produced by this training process to match the meaning of a user's question against documents even when the exact keywords do not overlap.
