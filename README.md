# Mini GPT from scratch

Word-level GPT in PyTorch, trained on Tiny Shakespeare.

- Model: 2 layers, 6 heads, 256-dim embeddings
- Results: train loss 3.71, val loss 5.00
- Improved val loss from 8.59 to 5.00 by shrinking the vocabulary and adding dropout

## Sample output
the sun : die the cloudy men enforce and the west say it is your ladyship : yield them , if you , then . henry bolingbroke lives better favour look with all of <unk> ? but that raised of that shall be thine own scroop : we shall soon live

Guided by Andrej Karpathy's "Let's build GPT" video.
