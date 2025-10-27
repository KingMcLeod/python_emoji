# Emoji CLI 🐍 

A simple command-line tool that prints a chosen emoji along with an optional message.  
Built using `argparse`, `emoji`, and tested with `pytest`.

---

## ✅ Setup

Create and activate a virtual environment:

```bash
# Create a virtual environment (name it whatever you like)
python3 -m venv testenv

# Activate it
source testenv/bin/activate
```
Install dependencies:
```bash
pip install -r requirements.txt
```

## 🏃🏽‍♂️ Run the Program
Example Command:
```bash
python3 make_emoji.py --name ":sparkles:" --msg "Hello"
```
Example output:
```

✨ Hello
```

## ⌚️ Time It
Measure how long the command runs:
```bash
time python3 make_emoji.py --name ":rocket:" --msg "Lift off"
```
Example output:
```
🚀 Lift off
python3 make_emoji.py --name ":rocket:" --msg "Lift off"  0.05s user 0.01s system 97% cpu 0.060 total
```
![Command Example Clip](assests/timeitclip.gif)


## ⚙️ Test
Run the provided smoke test:
```bash
pytest -q
```
If everything is working, you should see something like this:
```

.
1 passed in 0.07s
``` 

## ‼️ Notes
If you need info on the commands, help info is available:
```bash
python3 make_emoji.py --help
```
