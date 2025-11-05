# 🤖 Shibu Robo 

Hey! This is **Shibu**, a small open-source robot project inspired by Samsung Ballie and Amazon Astro.
We’re building it to be **local, private, and fun to hack on**.

🧠 Right now, **only the `commands/` folder is open for contributions.**
Please don’t modify `core/`, `models/`, or `shibu_main.py` — they’re still under development.

---

## 🚀 How to Run

```bash
git clone https://github.com/<your-username>/Shibu-Robo.git
cd Shibu-Robo
python3 -m venv myenv
source myenv/bin/activate
pip install -r requirements.txt
python3 shibu_main.py
```

---

## 📂 Folder Info

| Folder    | Purpose                                           |
| --------- | ------------------------------------------------- |
| core/     | Shibu’s brain (voice, LLM, mic logic) — locked 🔒 |
| commands/ | Add your own mini-skills 🧩                       |
| models/   | AI model files                                    |
| docs/     | Documentation and contribution info               |

---

## 🤝 How to Contribute

Fork → Add a file inside `commands/` → Test → Pull Request
PRs that touch anything else will be auto-rejected.

---

## 🪪 License

Licensed under **GPL-3.0**.
You can use, modify, and share it — just keep it open-source!

