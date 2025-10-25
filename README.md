# 🧠 AIToolBuzz — 16,763 AI Tools Dataset

Comprehensive dataset of **16,763 AI tools** compiled from [AIToolBuzz.com](https://aitoolbuzz.com), featuring categories, keywords, founding year, countries, websites, and status metadata.  
Ideal for **AI trend analysis, NLP tasks, and technology research**.

---

## 📦 Dataset Overview

| Column | Description |
|--------|-------------|
| Name | Tool’s official name |
| Link | Tool page on AIToolBuzz |
| Logo | Direct logo image URL |
| Category | Functional domain |
| Primary Task | Main purpose or capability |
| Keywords | Comma-separated descriptive tags |
| Year Founded | Year of inception |
| Short Description | Summary of tool features |
| Country | Origin or HQ |
| Industry | Industry classification |
| Technologies | Frameworks or core technologies |
| Website | Official product or company website |
| Website Status | Website availability (Active / Error / etc.) |

---

## 🧩 Example Entries

| Name | Category | Year Founded | Country | Website Status |
|------|-----------|---------------|----------|----------------|
| ChatGPT | Communication and Support | 2022 | Estonia | Active |
| Claude | Operations and Management | 2023 | United States | Active |

---

## 🧠 Provenance

- **Source:** [AIToolBuzz.com](https://aitoolbuzz.com)
- **Collection Method:** Automated data extraction (Python + BeautifulSoup)
- **Collected On:** October 2025
- **Curated By:** Devadigax
- **License:** CC BY 4.0 (Attribution Required)
- **Update Frequency:** Quarterly planned

---

## 🧮 Example Usage

```python
import pandas as pd
df = pd.read_csv("data/aitoolbuzz_kaggle_sample.csv")
print(df.head())
```

---

## 📚 Citation

AIToolBuzz (2025) — 16,763 AI Tools (Complete Directory with Metadata).
GitHub Repository: https://github.com/devadigax/aitoolbuzz-dataset

---

## ⚖️ License
**License:** [CC BY 4.0 — Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)  
You are free to share and adapt with attribution to **AIToolBuzz.com**.

---

## 🙏 Acknowledgment
This dataset is derived from public information listed on [AIToolBuzz.com](https://aitoolbuzz.com).  
Credit to the AIToolBuzz team for maintaining the original AI tools directory.
