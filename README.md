# Zhiyuan (Rachel) Yang

Neuroscience & Data Science · Oberlin College '27 · [GitHub](https://github.com/RachelY05) · zyang2@oberlin.edu

---

## About Me

I'm Rachel, a senior at Oberlin College studying Neuroscience and Data Science (Natural Sciences Concentration). I came to data science through neuroscience: the more I learned about how the brain works, the more I saw that the hard part of studying it is often less the biology than the data. Neural recordings are noisy, high-dimensional, and huge, and the conclusions we can draw from them depend on how carefully they are collected, cleaned, and modeled.

That's what keeps me working at the intersection of neuroscience, AI, and data science. I'm especially interested in brain-computer interfaces (BCIs), where signal processing, machine learning, and hardware all have to work together for a system to be useful to a real person. I spent this past year working at a BCI start-up in Shanghai, which showed me how much of that field runs on unglamorous data infrastructure: finding the right sources, keeping them clean, and turning them into something people can make decisions from.

After graduating, I hope to work in the neurotechnology / BCI industry on data and AI systems. In the long run, I want to help build the data and AI infrastructure that lets neurotechnology move from research labs into products people can rely on.

## Knowledge and Skills

**From coursework.** My math and statistics courses (Probability, Statistics and Modeling, Linear Algebra, and Differential Equations) gave me a foundation for understanding models instead of just running them. Differential equations turned out to be the bridge between my two majors: in Computational Neuroscience I used them to describe how a neuron's membrane voltage changes over time, then discretized them to simulate whole networks. Data Structures and my statistics courses taught me to think about the cost and assumptions behind each analysis choice, which mattered a lot once I started working with messy real-world data.

**From self-guided learning and my internship.** Much of what I know about building real data systems I learned on the job. I work mainly in Python, and I learned to build pipelines that pull from many APIs and websites, deal with broken encodings and anti-bot blocks, deduplicate records, and update incrementally instead of starting over. I also learned to choose storage that fits the data: MongoDB for documents, Neo4j for relationships, Qdrant for vector search, and SQLite for small structured tables. On the AI side, I designed LLM "agent skills" with structured JSON outputs, built retrieval-augmented generation workflows, and learned that an LLM classifier is only as trustworthy as the human-labeled data you check it against.

**How it connects.** Neurotechnology needs people who can work comfortably on both sides: people who understand the biology well enough to ask the right questions, and the data and engineering well enough to answer them at scale. My coursework gives me the first, and my projects and internship have been building the second. I'm currently deepening my machine learning skills (scikit-learn, and next, deep learning for neural signals) to close the gap between data infrastructure and modeling.

## Projects

**BCI Industry Report Pipeline (NeuralX internship, 2026).** My main project at NeuralX, a brain-computer interface start-up, was building a system that automatically collects industry reports on BCI. The first version was a set of one-off scripts, one per source, that were hard to maintain, so I rebuilt it as a single config-driven pipeline with separate search, filter, and extract stages that share a data format with the team's other crawlers. Most of the work went into coverage and quality. By systematically expanding search queries and handling pages that broke simple scrapers, I took the number of usable reports from about 30 to over 100. The pipeline was registered as company software (a software copyright), and building it taught me that reliable data collection is a real engineering problem, not a preliminary chore.

**LLM Relevance Filtering with Human Calibration (NeuralX internship, 2026).** Crawling returns hundreds of links, and many of them are irrelevant. I used an LLM to grade each link into relevance tiers, but I quickly realized I couldn't trust its scores without checking them. I wrote a stratified sampling script so the human-labeled set covered every score range and source fairly, then tuned the LLM's thresholds against those labels. This was the project where statistics from class became concrete for me: how you sample the evaluation set decides whether your accuracy number means anything.

**BCI Supply Chain Knowledge Graph (NeuralX internship, 2026).** BCI companies depend on a scattered network of suppliers, from electrodes and chips to signal-processing software. I designed a three-level taxonomy to classify nearly 4,000 supply-chain entities stored in Neo4j, then built an interactive 3D graph (about 900 nodes, with search and filters) so non-technical colleagues could explore how companies connect. The hardest part wasn't the visualization but the modeling decisions: what counts as a category, and where to draw the line between two similar ones.

**Recurrent Spiking Neural Network Simulator (Independent, MATLAB, 2025–2026).** I wanted to understand how networks of neurons behave, not just single neurons, so I built a recurrent network of leaky integrate-and-fire neurons from scratch without a simulation library. As the network grew, its activity collapsed into runaway synchronization. Diagnosing that led me to add chemical-synapse dynamics, which kept the network stable at 2.5× the size. I built raster plots and other diagnostics to show that population activity is smoother than single-neuron firing. [Link to GitHub repo]

**Adolescent Fertility & Female Education Dashboard (Team of 2, R & Python, 2025).** With a teammate, I studied how female education relates to adolescent fertility across countries. I led the modeling: I fitted and diagnosed multiple regression models on 2,000+ country-year observations, then turned the results into an interactive Streamlit app with Plotly charts and a regression-based predictor so viewers could explore the data themselves. [Link to live app] · [Link to GitHub repo]

**DATA401 Final Project (Fall 2026).** [One paragraph: the question you asked, the data you used, your methods, what you found, and what you'd do next.]

## Resume

[Download my resume (PDF)](resume.pdf)
