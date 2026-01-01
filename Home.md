<div align="center">

# 🌀 Welcome to Polygonal Spirals Wiki 🌀

### *where math meets art and hypnotic patterns are born*

![Spirals Banner](https://img.shields.io/badge/🔺%20🔷%20⬡%20⭕-Polygonal%20Spirals-blueviolet?style=for-the-badge)

</div>

---

## 👋 Hey There! 

welcome to the wiki for **let-us-play-polygonal-spirals**!   

this is your one-stop guide to understanding, running, and contributing to this collection of mesmerizing geometric patterns created with python's turtle graphics.  whether you're here to learn, experiment, or just stare at pretty spirals, you're in the right place.

---

## 🗺️ Navigation

| Page | What You'll Find |
|------|------------------|
| **🏠 [Home](Home)** | You are here! Overview and quick start |
| **✨ [Credits](Credits)** | The awesome people & things that made this possible |
| **🤝 [Contributing](Contributing)** | Want to add your own spirals? Start here! |

---

## 🎯 What Are Polygonal Spirals?

imagine drawing a triangle, but each side gets a little bit longer every time you draw it. you keep turning at the same angle, but because the sides are growing, you create this expanding, spiraling pattern. 

that's basically what we're doing here, but with: 
- 🔺 **Triangles** (3 sides)
- ⬠ **Pentagons** (5 sides)
- ⬡ **Hexagons** (6 sides)
- ⭕ **Circle-ish shapes** (50 sides!)

---

## ⚡ Quick Start

**1. Clone the repository**
```bash
git clone https://github.com/willow788/let-us-play-polygonal-spirals.git
cd let-us-play-polygonal-spirals
```

**2. Choose your spiral**
```bash
cd "Python Code Files/Hexagon Code"
```

**3. Run it!**
```bash
python main.py
```

**4. Get hypnotized** 👁️🌀

---

## 📚 The Math Behind It

it's surprisingly simple! 

**Formula for turning angle:**
```
angle = 360° / number_of_sides
```

**The spiral magic:**
```python
for i in range(iterations):
    forward(length)      # draw a line
    right(angle)         # turn
    length += 1          # THIS makes it a spiral! 
```

that `length += 1` is where the magic happens.  without it, you'd just get a regular polygon.  with it, you get an ever-expanding hypnotic pattern. 

---

## 🎨 Available Spirals

### 🔺 Triangle (3 sides)
- **Angle:** 120°
- **Color:** Green `#229302`
- **Iterations:** 500
- **Vibe:** Sharp and chaotic

### ⬠ Pentagon (5 sides)
- **Angle:** 72°
- **Color:** Magenta `#9C026B`
- **Iterations:** 500
- **Vibe:** Elegant and balanced

### ⬡ Hexagon (6 sides)
- **Angle:** 60°
- **Color:** Cyan
- **Iterations:** 2000
- **Vibe:** The OG, where it all started

### ⭕ Circle-ish (50 sides)
- **Angle:** 7.2°
- **Color:** Magenta `#9C026B`
- **Iterations:** 20000
- **Vibe:** Weird but fascinating

---

## 🔬 Want to Experiment?

here's what you can play with:

**Change Colors:**
```python
color("purple")  # or any color you like
bgcolor("white")  # try different backgrounds
```

**Modify Sides:**
```python
sides = 7  # try a heptagon! 
sides = 12  # or a dodecagon!
```

**Adjust Speed:**
```python
speed(0)   # fastest (instant)
speed(5)   # medium (watch it draw)
speed(1)   # slowest (very meditative)
```

**Change Growth Rate:**
```python
length += 2    # grows faster
length += 0.5  # grows slower
```

---

## 💬 Need Help?

- check out the **[Contributing](Contributing)** page if you want to add your own spirals
- look at the **[Credits](Credits)** page to see who made this happen
- peek at the code - it's super simple and well-commented

---

## 🎉 Fun Facts

- the hexagon spiral was the first one coded in this repo
- the 50-sided "circle" looks kinda like buri buri zaimon's nose from shinchan (if you know, you know)
- all the code was rewritten from scratch for each shape as practice (not because anyone's a donkey, but because practice makes perfect!)
- this whole project started on a chilly january morning

---

<div align="center">

### 🌟 Happy Spiraling! 🌟

*now go create something beautiful*

[⬅️ Back to Repository](https://github.com/willow788/let-us-play-polygonal-spirals)

</div>