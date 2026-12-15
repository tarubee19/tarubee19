# Tarun Achari

Mechanical Engineering undergraduate at IIT Kharagpur, with a minor in Artificial Intelligence and Machine Learning. I apply machine learning and signal processing to physiological signals from wearables (PPG and EEG), and I focus on when an estimate can be trusted: signal quality, participant-independent validation and calibrated uncertainty.

## Research interests

- Wearable health sensing: PPG signal quality, motion, contact pressure
- Biomedical signal processing (PPG, EEG) and intelligent biomedical systems
- Signal reliability and leakage-free, participant-independent evaluation
- Uncertainty-aware machine learning, including medical imaging

## Selected research projects

| Project | Question | Main finding |
|---|---|---|
| [earlobe-ppg-physiology-pressure](https://github.com/tarubee19/earlobe-ppg-physiology-pressure) | Is earlobe PPG a usable basis for blood-pressure sensing? Three pre-registered analyses of public data (Auricle earlobe and finger PPG; WF-PPG wrist PPG). | In a cold-pressor test finger amplitude fell 55% while earlobe amplitude changed +3%. Within people, shorter earlobe pulse arrival time went with higher SBP, with no significant held-out gain. |
| [wearable-ppg-signal-quality-hr](https://github.com/tarubee19/wearable-ppg-signal-quality-hr) | When can heart rate from an earring-form PPG device be trusted? | Random-window splits understated error by 36% compared with unseen participants. |
| [pressure-aware-ppg-wfppg](https://github.com/tarubee19/pressure-aware-ppg-wfppg) | Does wrist contact pressure (load-cell units, not arterial pressure) help judge PPG reliability? | No (ΔAUROC −0.0001); pulse amplitude fell as contact pressure rose. |
| [ppg-bp-tracking-morphology](https://github.com/tarubee19/ppg-bp-tracking-morphology) | Does PPG morphology add to calibration for tracking within-person blood-pressure change? | Lower SBP-change error in the MIMIC- and VitalDB-derived cohorts; see the repository for limitations. |
| [cardiac-signal-uq](https://github.com/tarubee19/cardiac-signal-uq) | Can finger PPG estimate stroke volume with calibrated uncertainty? | Split-conformal 90% intervals reached 90.5% coverage on a locked test set. |
| [basil-health-ai-assessment](https://github.com/tarubee19/basil-health-ai-assessment) | What does an EEG motor-imagery model actually use? | Fixing six pipeline defects lowered accuracy from 0.667 to 0.522; an eye-movement cue was driving the result. |

## Applied AI/ML and engineering

| Project | What it is |
|---|---|
| [InstaQuery](https://github.com/tarubee19/instaquery) | QLoRA fine-tuning of Qwen2.5-Coder-1.5B for text-to-SQL; execution accuracy 68.5% → 74.1% on 1,034 Spider questions |
| [AutoInsight](https://github.com/tarubee19/autoinsight) | LangGraph agents for CSV analysis with model-written code run in a Docker sandbox |
| [IT Support Copilot](https://github.com/tarubee19/Enterprise-IT-Support-Agentic-RAG-Copilot) | Agentic RAG with graded evidence, web fallback and refusal |
| [StockWise](https://github.com/tarubee19/stockwise) | LightGBM demand forecasts turned into an ordering policy; 14.8% lower cost than the baseline policy in simulation |
| [vol-var-india](https://github.com/tarubee19/vol-var-india) | Walk-forward volatility forecasting and VaR / ES backtesting for Nifty 50 stocks |
| [WashMate AI](https://github.com/tarubee19/washmate-ai) | ESP32 relay control, FastAPI backend and an LLM help desk for a hostel laundry queue |

## Skills

Python, SQL · signal processing (SciPy, WFDB), mixed-effects statistics · PyTorch, scikit-learn, LightGBM · Hugging Face Transformers, PEFT, vLLM · LangGraph, FastAPI, Docker

## Also

Head of Operations at the Aerial Robotics Kharagpur research group. Our team placed 1st of 75 at IIT Kharagpur's Platinum Jubilee Innovation Challenge with an autonomous firefighting drone.

Email: tarunachari.24@kgpian.iitkgp.ac.in · [LinkedIn](https://www.linkedin.com/in/tarun-achari-967521337)
