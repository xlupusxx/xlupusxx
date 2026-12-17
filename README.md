### Hi, I'm Emmanuel Castañeda Abarca «Lupus» 👋

I'm a master's student in Applied Artificial Intelligence at Tec de Monterrey. I'm interested in
understanding what neural networks learn internally, and in using machine learning to ask questions
about things I care about, like my own writing.

## Projects

**[neural-comparisons](https://github.com/xlupusxx/neural-comparisons)** · Do networks that see the same images,
but are trained for different objectives, end up learning the same thing inside?
I trained 42 networks (CNN, ResNet and ViT) on CIFAR-10 with six objectives (classification,
autoencoder, denoising, colorization, rotation prediction and contrastive learning) and compared their
representations layer by layer with CKA and linear probes. Then I compared them with real neurons:
mouse visual cortex (Allen Neuropixels) and macaque V4/IT (public data). Main finding: **the objective
matters more than the architecture**, and the objectives split into two families (reconstructing vs.
discriminating).
`PyTorch` · `NumPy` · `CKA / RSA`

**[fulmen-se-videns](https://github.com/xlupusxx/fulmen-se-videns)** · A map of my writing.
An unsupervised analysis of hundreds of my own texts (written in Spanish): a self-organizing map
(Kohonen network) discovers the themes without anyone defining them, and then the project measures how
similar my texts are, in form and content, to those of philosophers, playwrights and poets, with
confidence intervals and period by period.
`Python` · `embeddings` · `SOM` · `MLX`

**[reportaya](https://github.com/xlupusxx/reportaya)** · Team project for course TC5062.
An app to report and track maintenance issues in a condominium. Built by Manuel Medina, Alejandro
Arreola, Luis Guerrero and me. My part was the frontend, JWT authentication, deployment, CI and the
final fixes to the reporting flow.
`FastAPI` · `React` · `Docker`

> **How I work.** I built these projects in collaboration with Claude (Anthropic), an AI assistant: I
> pose the questions and make the decisions, run the experiments and review the results, and Claude
> writes a good part of the code with me. Each repository explains who did what, and I'm studying the
> code piece by piece to understand it in depth.

## Contact

📫 emmanuelabarca028@gmail.com · [LinkedIn](https://www.linkedin.com/in/emmanuel-castaneda-abarca)
