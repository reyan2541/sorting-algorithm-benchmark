<p align="center">
  <img src=".github/assets/banner.png" alt="Sorting Algorithm Benchmark" width="100%"/>
</p>

<h1 align="center">Sorting Algorithm Benchmark</h1>

<p align="center"><i>Selection, insertion, merge, heap and quick sort timed across sizes and presortedness</i></p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Topic-Algorithms-4f46e5?style=for-the-badge" alt="Topic"/>
  <img src="https://img.shields.io/badge/License-MIT-16a34a?style=for-the-badge" alt="License"/>
</p>

<p align="center">
  <a href="#-algorithms"><b>Algorithms</b></a> · <a href="#-run"><b>Run</b></a> · <a href="https://my-portfolio-main-anwar.vercel.app"><b>Author</b></a>
</p>

---

## ⚙️ Overview

An empirical study of classic sorting algorithms in **Java**. The benchmark times each algorithm
over growing input sizes and three levels of **presortedness** (random, half-sorted and fully
sorted), so you can see how theory (O(n²) vs O(n log n)) plays out in practice.
The accompanying analysis is in `Algorithm Assignment Report.docx`.

## 🧮 Algorithms

| Algorithm | Best | Average | Worst | Space |
|---|---|---|---|---|
| Selection sort | O(n²) | O(n²) | O(n²) | O(1) |
| Insertion sort | O(n) | O(n²) | O(n²) | O(1) |
| Merge sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Heap sort | O(n log n) | O(n log n) | O(n log n) | O(1) |
| Quick sort | O(n log n) | O(n log n) | O(n²) | O(log n) |

## 🔬 How the benchmark works

- Array sizes run from `START` to `STOP` in steps of `STEPS`
- For each size, inputs are generated at presortedness **0, 0.5 and 1** (`generateArray`)
- Each configuration is repeated `REP` times and timed with `System.nanoTime()`
- Choose the algorithm to measure by enabling its line in `main`

## 🚀 Run

```bash
git clone https://github.com/reyan2541/sorting-algorithm-benchmark.git
cd sorting-algorithm-benchmark
javac Sort.java
java Sort
```

---

## 👤 Author

**Anwar Gashaw Yimam**: AI Engineer & Full-Stack Developer · MSc in Artificial Intelligence, Addis Ababa University

<p>
  <a href="https://my-portfolio-main-anwar.vercel.app"><img src="https://img.shields.io/badge/Portfolio-0f766e?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/anwar-gashaw-yimam-518335260/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://github.com/reyan2541"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
</p>

## 📄 License

Released under the [MIT License](LICENSE). If this project helped you, consider giving it a ⭐.
