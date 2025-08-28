# Fractal Tree Generator

A beautiful and mesmerizing fractal tree visualization created using Python's turtle graphics library. This project generates recursive tree structures with varying branch colors and sizes to create stunning fractal patterns.

## 🌳 About

This project implements a fractal tree algorithm that creates recursive branching patterns resembling natural tree structures. The tree grows through recursive function calls, with each branch becoming smaller and changing color as it progresses through different levels of recursion.

## ✨ Features

- **Recursive Tree Generation**: Creates fractal patterns through recursive branching
- **Dynamic Color Gradients**: Each level of the tree displays a different shade of green
- **Customizable Parameters**: Adjustable tree size, recursion depth, and branching angles
- **Smooth Animation**: Fast rendering with turtle graphics
- **Mathematical Beauty**: Demonstrates the elegance of recursive algorithms in nature

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- turtle graphics library (included with Python standard library)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/0PKunal/Fractal-Tree.git
cd Fractal-Tree
```

2. Run the program:
```bash
python Fractal-Tree.py
```

## 📋 How It Works

The fractal tree is generated using the following algorithm:

1. **Base Case**: If the recursion level is greater than 0, continue drawing
2. **Draw Base**: Draw the main trunk of the current branch
3. **Branch Right**: Turn right by the specified angle and recursively draw a smaller branch
4. **Branch Left**: Turn left and recursively draw another smaller branch
5. **Return**: Move back to the original position

### Key Parameters

- **Size**: Initial size of the tree trunk (default: 80)
- **Level**: Recursion depth controlling tree complexity (default: 7)
- **Angle**: Branching angle in degrees (default: 30°)
- **Scale Factor**: Size reduction for each level (default: 0.8)

## 🎨 Customization

You can modify the following parameters in the code:

```python
# Tree parameters
size = 80        # Initial trunk size
level = 7        # Recursion depth (try values between 5-10)
angle = 30       # Branching angle (try 20-45 degrees)
scale = 0.8      # Size reduction factor (try 0.7-0.9)
```

## 📁 Project Structure

```
Fractal-Tree/
├── README.md              # Project documentation
├── Fractal-Tree.py        # Main fractal tree implementation
├── examples/              # Example outputs and variations
│   ├── tree_level_5.png   # Tree with 5 recursion levels
│   ├── tree_level_7.png   # Tree with 7 recursion levels
│   └── tree_level_10.png  # Tree with 10 recursion levels
├── src/                   # Source code organization
│   ├── fractal_tree.py    # Refactored main code
│   └── config.py          # Configuration parameters
└── docs/                  # Additional documentation
    ├── algorithm.md       # Detailed algorithm explanation
    └── variations.md      # Different fractal patterns
```

## 🔧 Code Example

```python
from turtle import *

def fractal_tree(size, level):
    if level > 0:
        # Set color based on recursion level
        pencolor(0, 255//level, 0)
        
        # Draw the trunk
        forward(size)
        
        # Draw right branch
        right(30)
        fractal_tree(0.8 * size, level-1)
        
        # Draw left branch  
        left(60)
        fractal_tree(0.8 * size, level-1)
        
        # Return to original position
        right(30)
        backward(size)

# Generate the tree
speed('fastest')
right(-90)  # Face upward
fractal_tree(80, 7)
```

## 🎯 Variations to Try

1. **Different Angles**: Try angles like 15°, 45°, or 60° for different tree shapes
2. **Varying Scale Factors**: Use 0.7 for bushier trees or 0.9 for more sparse trees
3. **Color Schemes**: Modify the color calculation for different visual effects
4. **Asymmetric Trees**: Use different angles for left and right branches

## 🤝 Contributing

Contributions are welcome! Here are some ideas for improvements:

- Add command-line arguments for easy parameter adjustment
- Implement different color schemes (autumn, winter themes)
- Add random variation to branch angles for more natural appearance
- Create animated growing effect
- Export tree images to files
- Add GUI for interactive parameter adjustment

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Inspired by the mathematical beauty of fractals in nature
- Built using Python's turtle graphics library
- Demonstrates recursive programming concepts

---
**Help!**
- *This README.md file is created by AI, its may have some misteks*
- *Please contribute*


⭐ **Star this repository if you found it helpful!** ⭐