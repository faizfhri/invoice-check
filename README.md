# Invoice check

Can AI check that an invoice has its duty stamp (*meterai*) and signature? For my undergraduate thesis, I tested whether vision-language models could do this without any training, using only instructions.

This repo has the code for the five setups I compared, and the original Streamlit dashboard, which you can run on your computer.

**[Try the demo](https://faizfahri.dev/demo/invoice-check/)** · **[Read about the project](https://faizfahri.dev/projects/invoice-check/)**

![Dashboard with the main results and the mix of test invoices](images/dashboard.png)

*This is the original dashboard, in Indonesian. The demo on my site is in English.*

## Results

Each setup was tested on the same 400 invoices.

| Setup | Instructions | Checks | Model | Stamp F1 | Signature F1 | Both right | Time per invoice |
|---|---|---|---|---|---|---|---|
| **K1** | Zero-shot | One pass | Qwen2.5-VL-7B | 95.3% | **91.9%** | **89%** | 3.54s |
| K2 | Few-shot | One pass | Qwen2.5-VL-7B | 95.8% | 87.9% | 84% | 2.77s |
| K3 | Few-shot | Two passes | Qwen2.5-VL-7B | 95.3% | 90.9% | 88% | 4.73s |
| K4 | Few-shot | Two passes | Qwen2.5-VL-7B, compressed (AWQ) | 96.1% | 88.6% | 86.5% | **2.42s** |
| K5 | Few-shot | Two passes | Qwen3-VL-8B | **99.8%** | 88.2% | 87.75% | 3.96s |

- **Zero-shot** means the model only gets instructions. **Few-shot** adds examples, written as text.
- **One pass** checks the stamp and signature together. **Two passes** checks them separately.

I recommended K1. It was right most often on both checks together, even though it's the simplest setup. Adding examples made it worse at signatures: false alarms went from 7 to 31.

Its main weakness is complete invoices. 37 of its 44 mistakes were on invoices that had both a stamp and a signature, where it missed at least one of them.

## About the data

The 400 test invoices were made from 101 real ones by adding and removing stamps and signatures. The real invoices are confidential, so they aren't here, and the file names in the results have been replaced.

## Run the dashboard

You need Python 3.10 or newer.

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Where things are

| Path | What's inside |
|---|---|
| `app.py` and `pages/` | The dashboard |
| `data/` | Predictions, model answers and timing for each setup |
| `experiments/` | The script for each setup, including its full instructions |

The scripts in `experiments/` need your own PDFs, sorted into four folders (`kelas_1` to `kelas_4`), and a model running locally with an OpenAI-compatible API such as vLLM.

## Contact

Muhammad Faiz Fahri: [faizfahri.dev](https://faizfahri.dev)
