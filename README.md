<p align="center">
  <img src="images/logo.png" width="640" alt="PolarisKit Tiled Expansion">
</p>

# 🗺️ PolarisKit Tiled Expansion  
_Load, render, and interact with Tiled maps in your PolarisKit games_

The **Tiled Expansion** is a modular add-on for **PolarisKit** that brings full support for **Tiled (.tmx)** map integration in Pygame. Build levels visually in [Tiled Map Editor](https://www.mapeditor.org/), then load and interact with them directly in your game using PolarisKit’s structure.

---

## ⚡ Features

- 🗺️ Load `.tmx` maps exported from Tiled  
- 🎨 Render tilemaps with built-in drawing functions  
- 🚪 Supports multiple layers, including collision and object layers  
- 🧭 Easily access map metadata, properties, and entities  
- 🧱 PolarisKit-style modular integration  
- 📄 README integration guide included  

---

## 📁 What's Included

- `tiled_manager.py` – TMX file loader and renderer  
- `tiled_scene_example.py` – Sample scene that loads and draws a Tiled map  
- `assets/tiled_test_map.tmx` – Sample map (editable in Tiled)  
- `README.md` – Full integration instructions  

---

## 🛠️ Setup & Usage

1. **Copy `tiled_manager.py`** into your PolarisKit project  
2. Design your levels using Tiled and export as `.tmx`  
3. In your scene, load with `TiledMap("path/to/map.tmx")`  
4. Use `map.draw(surface)` in your scene’s `render()` loop  
5. Access layers, tiles, and metadata via helper methods  

---

## 🧩 Compatibility

- Requires PolarisKit v3.0 or later  
- Python 3.8+  
- Pygame 2.x  
- [Tiled Map Editor](https://www.mapeditor.org/)  

---

## 🧪 Dev Notes

This expansion does not replace PolarisKit’s scene or asset systems, it integrates directly with them. Use Tiled to handle layout, collision zones, or level logic, and PolarisKit to manage transitions, input, and gameplay.

---

## 🏷️ Licensing & Access

> This expansion is part of a **paid toolkit** under **SB Studios**.  
> For access, visit the [Ko-fi Store](https://ko-fi.com/sbstudios) or inquire via LinkedIn.

---

## 🧊 Built By

Marco @ **SB Studios**  
[GitHub](https://github.com/marcogonzalez99) · [LinkedIn](https://www.linkedin.com/in/marco-a-gonzalez99)
