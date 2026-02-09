---
name: algorithmic-art
description: Creates algorithmic art and generative designs using computational creativity techniques.
---

# Algorithmic Art Creator

This skill guides Claude in creating algorithmic art—visual artwork generated through computational processes and mathematical rules. Use this skill when creating generative art, procedural designs, fractal patterns, or any artwork driven by algorithms rather than traditional hand-drawing methods.

## What is Algorithmic Art?

Algorithmic art is created by defining a set of rules, procedures, or mathematical equations that generate visual patterns. The artist designs the system (the algorithm), and then lets the code produce the artwork. This approach can create intricate, complex, and often surprising outcomes that would be difficult or impossible to create by hand.

## When to Use This Skill

Use this skill when:
- Creating generative or procedural art
- Designing fractal patterns or mathematical visualizations
- Building interactive visual systems
- Exploring computational creativity
- Creating artwork through code-based processes
- Generating variations of visual patterns
- Building data visualizations with artistic intent
- Creating rule-based designs

## Algorithmic Art Techniques

### 1. Fractal Art

Generate self-similar patterns at different scales using mathematical equations:

- **Mandelbrot Set**: Classic fractal based on complex number iteration
- **Julia Sets**: Related to Mandelbrot, creates diverse organic patterns
- **L-Systems**: Grammar-based fractals, great for plant-like structures
- **IFS (Iterated Function Systems)**: Creates ferns, trees, and natural forms
- **Recursive Patterns**: Self-referential shapes that repeat at different scales

**Best for**: Natural-looking patterns, infinite detail, mathematical beauty

### 2. Generative Systems

Create systems where small rules produce complex emergent behavior:

- **Particle Systems**: Thousands of particles following simple rules
- **Flow Fields**: Vector fields guiding particle movement
- **Attraction/Repulsion**: Points attracting or repelling each other
- **Flocking Behaviors**: Simulating birds, fish, or crowd movement
- **Reaction-Diffusion**: Chemical-inspired patterns (Turing patterns)

**Best for**: Organic movement, natural phenomena, dynamic compositions

### 3. Cellular Automata

Grid-based systems where cells evolve based on neighbor states:

- **Conway's Game of Life**: Classic emergence from simple rules
- **Elementary Cellular Automata**: 1D patterns (Wolfram's Rule 30, 110, etc.)
- **2D Automata**: Custom rules creating unique patterns
- **3D Automata**: Volumetric patterns and structures

**Best for**: Emergent complexity, pattern exploration, mathematical art

### 4. Procedural Geometry

Algorithmically generate shapes and structures:

- **Voronoi Diagrams**: Organic cell-like divisions
- **Delaunay Triangulation**: Creates triangular meshes
- **Perlin/Simplex Noise**: Natural-looking randomness
- **Recursive Subdivision**: Koch snowflake, Sierpinski triangle
- **Parametric Curves**: Lissajous figures, spirals, roses

**Best for**: Geometric precision, architectural forms, organic divisions

### 5. Tile-Based Systems

Create patterns through systematic arrangement:

- **Truchet Tiles**: Simple tiles creating complex patterns
- **Substitution Tilings**: Penrose tilings, Girih patterns
- **Wang Tiles**: Non-periodic tiling systems
- **Islamic Geometric Patterns**: Mathematical tile arrangements

**Best for**: Infinite patterns, decorative art, symmetry exploration

### 6. Randomness and Noise

Controlled chaos within defined parameters:

- **Monte Carlo Methods**: Random sampling creating distributions
- **Random Walks**: Drunken walk patterns, Brownian motion
- **Noise Functions**: Perlin, Simplex, Value noise for terrain-like textures
- **Stochastic Processes**: Probability-driven pattern generation

**Best for**: Natural variation, texture generation, unpredictability

### 7. Mathematical Visualizations

Turn equations into visual form:

- **Trigonometric Art**: Sine waves, spirals, rose curves
- **Complex Number Plots**: Phase plots, domain coloring
- **Strange Attractors**: Lorenz, Rössler, Clifford attractors
- **Differential Equations**: Visualizing mathematical behavior
- **Prime Number Patterns**: Ulam spiral, Sacks spiral

**Best for**: Mathematical beauty, educational visuals, abstract forms

### 8. Evolutionary Art

Art that evolves over generations:

- **Genetic Algorithms**: Evolve toward aesthetic fitness
- **Interactive Evolution**: User-guided selection
- **Mutation and Crossover**: Combining traits from parent designs
- **Fitness Functions**: Define what makes "good" art

**Best for**: Exploration, surprising results, interactive creation

## Implementation Approach

When creating algorithmic art, follow this process:

### Step 1: Choose Technique

Select the algorithmic technique that best fits the desired outcome. Consider:
- **Fractals**: For infinite detail and self-similarity
- **Particle Systems**: For organic movement and flow
- **Cellular Automata**: For emergent patterns
- **Procedural Geometry**: For geometric precision
- **Noise Functions**: For natural variation

### Step 2: Define Parameters

Establish the rules and parameters:
- Canvas size and resolution
- Color palette and mapping
- Iteration count or recursion depth
- Random seed (for reproducibility)
- Mathematical constants and coefficients

### Step 3: Implement Algorithm

Write the code to generate the artwork:

```python
# Example: Simple fractal tree
import matplotlib.pyplot as plt
import numpy as np

def draw_tree(x, y, angle, depth, length_factor=0.7):
    if depth == 0:
        return
    
    # Calculate branch end point
    x2 = x + np.cos(np.radians(angle)) * depth * 10
    y2 = y + np.sin(np.radians(angle)) * depth * 10
    
    # Draw branch
    plt.plot([x, x2], [y, y2], 'brown', linewidth=depth)
    
    # Recursively draw sub-branches
    draw_tree(x2, y2, angle - 25, depth - 1, length_factor)
    draw_tree(x2, y2, angle + 25, depth - 1, length_factor)

# Create the artwork
plt.figure(figsize=(10, 10))
plt.axis('equal')
plt.axis('off')
draw_tree(0, 0, 90, 10)
plt.tight_layout()
plt.savefig('fractal_tree.png', dpi=300, bbox_inches='tight')
```

### Step 4: Iterate and Refine

Adjust parameters to explore variations:
- Try different random seeds
- Modify color schemes
- Adjust recursion depth
- Change mathematical constants
- Experiment with composition

### Step 5: Output

Save the artwork in appropriate formats:
- **PNG/JPEG**: For static images
- **SVG**: For vector-based algorithmic art
- **GIF**: For animated algorithmic art
- **PDF**: For print-ready output

## Tools and Languages

### Python (Recommended)

**Libraries:**
- `matplotlib`: 2D plotting and visualization
- `numpy`: Mathematical operations
- `PIL/Pillow`: Image manipulation
- `cairo`: Vector graphics
- `processing.py`: Port of Processing
- `scikit-image`: Image processing
- `scipy`: Scientific computing

**Example setup:**
```bash
pip install matplotlib numpy pillow pycairo
```

### JavaScript/p5.js

For web-based and interactive algorithmic art:
- `p5.js`: Processing for the web
- `Canvas API`: Direct pixel manipulation
- `Three.js`: 3D algorithmic art

### Processing

Dedicated environment for creative coding:
- Built specifically for visual artists
- Easy to learn
- Great community and examples

## Design Principles

When creating algorithmic art:

1. **Start Simple**: Begin with basic rules, complexity emerges naturally
2. **Embrace Randomness**: Controlled randomness creates natural variation
3. **Use Iteration**: Repeated application of simple rules creates complexity
4. **Consider Scale**: Patterns work differently at different scales
5. **Experiment with Parameters**: Small changes can produce vastly different results
6. **Think in Systems**: Design the rules, not the final image
7. **Balance Control and Surprise**: Guide the algorithm but allow for emergence
8. **Use Mathematical Beauty**: Equations often produce aesthetically pleasing results

## Color in Algorithmic Art

### Color Mapping Strategies

- **Mathematical Mapping**: Map iteration counts or values to colors
- **Gradient Mapping**: Interpolate between key colors
- **Palette-Based**: Use predefined color palettes
- **HSV Manipulation**: Vary hue, saturation, or value algorithmically
- **Domain Coloring**: Use complex number phase for color

### Example Color Schemes

```python
# Gradient from black to white through blue
def value_to_color(value, max_value):
    normalized = value / max_value
    if normalized < 0.5:
        # Black to blue
        blue = int(normalized * 2 * 255)
        return (0, 0, blue)
    else:
        # Blue to white
        green_red = int((normalized - 0.5) * 2 * 255)
        return (green_red, green_red, 255)

# HSV-based coloring
def hue_from_angle(angle):
    hue = (angle % 360) / 360.0
    # Convert HSV to RGB using colorsys
    import colorsys
    return colorsys.hsv_to_rgb(hue, 0.8, 0.9)
```

## Example Algorithms

### Mandelbrot Set

```python
import numpy as np
import matplotlib.pyplot as plt

def mandelbrot(c, max_iter=100):
    z = 0
    for n in range(max_iter):
        if abs(z) > 2:
            return n
        z = z*z + c
    return max_iter

# Generate image
width, height = 800, 800
xmin, xmax, ymin, ymax = -2.5, 1.0, -1.25, 1.25

x = np.linspace(xmin, xmax, width)
y = np.linspace(ymin, ymax, height)
X, Y = np.meshgrid(x, y)
C = X + 1j * Y

# Calculate Mandelbrot set
image = np.zeros((height, width))
for i in range(height):
    for j in range(width):
        image[i, j] = mandelbrot(C[i, j])

# Visualize
plt.figure(figsize=(10, 10))
plt.imshow(image, extent=[xmin, xmax, ymin, ymax], cmap='hot', interpolation='bilinear')
plt.colorbar()
plt.title('Mandelbrot Set')
plt.savefig('mandelbrot.png', dpi=300)
```

### Particle Flow Field

```python
import numpy as np
import matplotlib.pyplot as plt

class Particle:
    def __init__(self, x, y):
        self.x = x
        self.y = y
        self.history = [(x, y)]
    
    def update(self, flow_field):
        # Get flow direction at particle position
        fx, fy = flow_field(self.x, self.y)
        self.x += fx * 0.5
        self.y += fy * 0.5
        self.history.append((self.x, self.y))

def flow_field(x, y):
    # Simple noise-based flow field
    angle = np.sin(x * 0.05) * np.cos(y * 0.05) * np.pi * 2
    return np.cos(angle), np.sin(angle)

# Create particles
particles = [Particle(np.random.rand() * 800, np.random.rand() * 800) 
             for _ in range(1000)]

# Update particles
for _ in range(100):
    for p in particles:
        p.update(flow_field)

# Draw
plt.figure(figsize=(10, 10))
plt.xlim(0, 800)
plt.ylim(0, 800)
plt.axis('off')
for p in particles:
    x, y = zip(*p.history)
    plt.plot(x, y, alpha=0.3, linewidth=0.5)
plt.savefig('flow_field.png', dpi=300, bbox_inches='tight')
```

### Voronoi Diagram Art

```python
from scipy.spatial import Voronoi, voronoi_plot_2d
import matplotlib.pyplot as plt
import numpy as np

# Generate random points
np.random.seed(42)
points = np.random.rand(50, 2) * 100

# Create Voronoi diagram
vor = Voronoi(points)

# Plot with custom colors
fig, ax = plt.subplots(figsize=(10, 10))
voronoi_plot_2d(vor, ax=ax, show_vertices=False, line_colors='black', 
                line_width=2, point_size=0)

# Color each region
for region in vor.regions:
    if not -1 in region and len(region) > 0:
        polygon = [vor.vertices[i] for i in region]
        color = np.random.rand(3,)
        ax.fill(*zip(*polygon), color=color, alpha=0.4)

ax.set_xlim([0, 100])
ax.set_ylim([0, 100])
ax.axis('off')
plt.tight_layout()
plt.savefig('voronoi_art.png', dpi=300, bbox_inches='tight')
```

## Tips for Creating Algorithmic Art

1. **Use Randomness with Seeds**: Set `np.random.seed()` or `random.seed()` for reproducible results
2. **Start with Low Resolution**: Test algorithms quickly before high-res rendering
3. **Save Parameters**: Document the exact parameters that created interesting results
4. **Layer Techniques**: Combine multiple algorithmic approaches in one piece
5. **Consider Performance**: Some algorithms are computationally expensive; optimize for large canvases
6. **Export High Resolution**: Create print-quality output (300 DPI or higher)
7. **Explore Parameter Space**: Systematically vary parameters to discover patterns
8. **Document the Process**: The algorithm itself is part of the artwork

## Animation

Algorithmic art can be animated by:
- Varying parameters over time
- Showing evolution of iterative processes
- Animating particle systems
- Creating morphing fractals
- Visualizing time-dependent equations

```python
import matplotlib.animation as animation

fig, ax = plt.subplots()

def update(frame):
    ax.clear()
    # Update artwork based on frame number
    angle = frame * 0.1
    # ... draw frame ...
    return ax,

ani = animation.FuncAnimation(fig, update, frames=100, interval=50)
ani.save('algorithmic_animation.gif', writer='pillow')
```

## Interactive Algorithmic Art

For web-based interactive experiences:

```javascript
// p5.js example
let particles = [];

function setup() {
  createCanvas(800, 800);
  for (let i = 0; i < 100; i++) {
    particles.push(new Particle());
  }
}

function draw() {
  background(0, 10); // Fade effect
  
  for (let p of particles) {
    p.update();
    p.show();
  }
}

function mouseMoved() {
  // React to mouse movement
  particles.forEach(p => p.applyForce(mouseX, mouseY));
}
```

## Philosophical Considerations

Algorithmic art raises interesting questions:

- **Authorship**: Who is the artist—the programmer or the algorithm?
- **Intentionality**: Is the surprise element essential to algorithmic art?
- **Reproducibility**: Can truly random art be reproduced?
- **Creativity**: Can algorithms be creative, or only execute human creativity?

The beauty of algorithmic art lies in this tension between control and emergence, between the designed system and the unexpected results it produces.

## Resources

- **Learning**: Processing tutorials, Coding Train videos, Generative Design book
- **Inspiration**: @generateme_, @manoloidee, @inconvergent on Twitter/X
- **Communities**: r/generative, r/creativecoding, Processing forums
- **Books**: "The Nature of Code" by Daniel Shiffman, "Generative Design" by Benedikt Groß

## Summary

Algorithmic art transforms code into canvas, where mathematical rules and computational processes become the medium of artistic expression. Start with simple rules, embrace emergence, and explore the infinite possibilities that arise when algorithms meet aesthetics.
