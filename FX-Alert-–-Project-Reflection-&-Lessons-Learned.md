# 📊 FX Alert – Project Reflection & Lessons Learned

## 🛠 What This Project Solves
A personal tool to decide when to exchange THB → USD using live data, not gut feeling.

---

## 🧱 Key Technologies Used
- Python, Streamlit
- Pandas, NumPy, Matplotlib
- Frankfurter API (no key)
- Git, GitHub, Streamlit Cloud

---

## ❗ Challenges Faced
| Problem | How I Solved It |
|--------|------------------|
| API key errors from fake redirects | Used `curl` and response debugging |
| MT5 API not installable on macOS | Switched to public API (Frankfurter) |
| Missing packages on Streamlit Cloud | Fixed `requirements.txt` |
| Chart readability issues | Rotated dates, filtered MA lines |
| Git push errors | Learned to use `pull --rebase` and resolve conflicts |

---

## ✅ Wins
- Built an end-to-end FX decision support tool
- Made it visual and user-friendly
- Deployed a fully working app with live data and zero login

---

## 📌 Link to App
[https://fxalertproject.streamlit.app](https://fxalertproject.streamlit.app)