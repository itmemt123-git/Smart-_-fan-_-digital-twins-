# Smart-_-fan-_-digital-twins-
import random
import threading
import tkinter as tk
from transformers import pipeline

LIMIT = 80  # example safe temperature in C
temp = 60.0
angle = 0
chat = pipeline("text-generation", model="Qwen/Qwen3-0.6B")


def status():
    return "TOO HOT" if temp > LIMIT else "NORMAL"


def update():
    global temp
    temp = min(100, max(40, temp + random.uniform(-3, 4)))
    color = "red" if temp > LIMIT else "green"
    reading.config(text=f"{temp:.1f} C  {status()}", fg=color)
    root.after(2000, update)


def spin():
    global angle
    hot = temp > LIMIT
    angle = (angle + (25 if hot else 12)) % 360
    for i, blade in enumerate(blades):
        canvas.itemconfig(blade, start=angle + i * 120,
                          fill="tomato" if hot else "steelblue")
    root.after(30, spin)


def ask():
    prompt = (f"Fan motor temperature is {temp:.1f} C. Safe limit is {LIMIT} C. "
              f"Status is {status()}. Answer in two short sentences: {box.get()}")
    answer.config(text="Thinking...")
    button.config(state="disabled")
    reply = []

    def work():  # runs in the background so the fan keeps spinning
        result = chat([{"role": "user", "content": prompt}], max_new_tokens=80,
                      tokenizer_encode_kwargs={"enable_thinking": False})
        reply.append(result[0]["generated_text"][-1]["content"])

    thread = threading.Thread(target=work, daemon=True)
    thread.start()

    def check():
        if thread.is_alive():
            root.after(200, check)
            return
        answer.config(text=reply[0] if reply else "Error. Check the terminal.")
        button.config(state="normal")

    check()


root = tk.Tk()
root.title("Smart Fan Digital Twin")
reading = tk.Label(root, font=("Arial", 28))
reading.pack(padx=20, pady=10)

canvas = tk.Canvas(root, width=240, height=240, highlightthickness=0)
canvas.pack()
canvas.create_oval(10, 10, 230, 230, width=4, outline="gray")
blades = [canvas.create_arc(30, 30, 210, 210, start=i * 120, extent=60,
                            fill="steelblue", outline="") for i in range(3)]
canvas.create_oval(102, 102, 138, 138, fill="black")

box = tk.Entry(root, width=50)
box.insert(0, "Is my fan okay?")
box.pack(padx=20, pady=10)
button = tk.Button(root, text="Ask AI", command=ask)
button.pack()
answer = tk.Label(root, wraplength=400)
answer.pack(padx=20, pady=10)

update()
spin()
root.mainloop()
