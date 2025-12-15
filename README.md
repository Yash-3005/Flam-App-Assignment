# Interactive Bézier Curve with Physics & Sensor Control

An interactive visualization of cubic Bézier curves with real-time physics simulation and multi-modal input support. This application demonstrates advanced mathematical concepts through an engaging, touch-responsive interface that works on both desktop and mobile devices.

![Bézier Physics Demo](https://img.shields.io/badge/HTML5-Canvas-orange) ![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-yellow) ![Physics](https://img.shields.io/badge/Physics-Spring--Damper-blue)

## 🎯 Features

### Core Functionality
- **Real-time Bézier Curve Rendering**: Smooth cubic Bézier curves with customizable sampling rates
- **Physics-Based Animation**: Spring-damper system controls control points with realistic motion
- **Tangent Visualization**: Real-time display of curve tangents at regular intervals
- **Interactive Control**: Direct manipulation via mouse, touch, or device orientation

### Input Methods
- **Mouse Control**: Move cursor to influence the curve with "wind" effect
- **Click/Touch Dragging**: Direct manipulation mode for precise control
- **Gyroscope/Accelerometer**: Tilt-based control on mobile devices (iOS/Android)

### Visual Features
- Background grid for spatial reference
- Glowing neon aesthetic with customizable colors
- Control point handles showing curve construction
- Real-time tangent lines in contrasting color
- Responsive design adapting to any screen size

## 🚀 Getting Started

### Prerequisites
- Modern web browser with HTML5 Canvas support
- JavaScript enabled
- (Optional) Mobile device with orientation sensors for gyro control

### Installation

1. **Clone or Download**
   ```bash
   git clone <repository-url>
   cd FlamApp_Yash
   ```

2. **Open in Browser**
   ```bash
   # Simply open the file
   open index.html
   
   # Or serve with a local server (recommended)
   python -m http.server 8000
   # Then navigate to http://localhost:8000
   ```

3. **That's it!** No build process or dependencies required.

## 📱 Usage

### Desktop
- **Move Mouse**: The curve gently follows your cursor with a "floating rope" effect
- **Click and Drag**: Hold mouse button to directly manipulate the control points
- **Observe**: Watch tangent lines (pink) show the curve's instantaneous direction

### Mobile/Tablet
- **Touch and Drag**: Tap and drag to control the curve
- **Enable Sensors** (iOS): Tap the "Enable Sensors" button to allow gyroscope access
- **Tilt Device**: Physical tilting controls the curve position (auto-enabled on Android)

### Controls
- The curve has 4 points:
  - **P₀ & P₃** (gray): Fixed endpoints at screen edges
  - **P₁ & P₂** (cyan): Dynamic control points with physics

## 🧮 Mathematical Foundation

### Cubic Bézier Curve Formula

The curve position at parameter `t` (0 ≤ t ≤ 1) is calculated using:

```
B(t) = (1-t)³P₀ + 3(1-t)²tP₁ + 3(1-t)t²P₂ + t³P₃
```

Where:
- `P₀`, `P₃` are fixed endpoints
- `P₁`, `P₂` are dynamic control points
- `t` is the interpolation parameter

### Tangent Vector (First Derivative)

The curve's direction at parameter `t` is:

```
B'(t) = 3(1-t)²(P₁-P₀) + 6(1-t)t(P₂-P₁) + 3t²(P₃-P₂)
```

This derivative is normalized and visualized as pink lines along the curve.

### Physics Simulation

Control points use a **spring-damper system**:

```
F = -k(x - x_target) - c·v
a = F/m
v = v + a·dt
x = x + v·dt
```

Where:
- `k` = spring stiffness (0.05 - 0.2 depending on interaction mode)
- `c` = damping coefficient (0.88)
- `x_target` = rest position (influenced by input)
- `v` = velocity
- `a` = acceleration

## 🏗️ Code Architecture

### Class Structure

```
Vec2                    → 2D Vector math utilities
├─ add(v)              → Vector addition
├─ sub(v)              → Vector subtraction
├─ mult(s)             → Scalar multiplication
├─ mag()               → Magnitude/length
├─ normalize()         → Unit vector
└─ dist(v)             → Distance to another vector

PhysicsPoint           → Spring-damper physics node
├─ pos                 → Current position
├─ vel                 → Current velocity
├─ acc                 → Current acceleration
├─ target              → Rest position
├─ update()            → Physics step
└─ setTarget(x, y)     → Update rest position
```

### Key Functions

| Function | Purpose |
|----------|---------|
| `getBezierPoint(t, p0, p1, p2, p3)` | Calculate point on curve at parameter t |
| `getBezierTangent(t, p0, p1, p2, p3)` | Calculate tangent direction at parameter t |
| `handleInput(x, y)` | Process mouse/touch input |
| `handleOrientation(event)` | Process device tilt sensors |
| `loop(timestamp)` | Main animation frame loop |

### Rendering Pipeline

1. **Clear Canvas**: Fill with dark background
2. **Draw Grid**: Visual reference lines
3. **Draw Control Handles**: Dashed lines connecting control points
4. **Draw Bézier Curve**: Main cyan curve (sampled at `T_STEP` = 0.02)
5. **Draw Tangents**: Pink tangent lines every 0.1t
6. **Draw Control Points**: Circles at P₀, P₁, P₂, P₃

## ⚙️ Configuration

### Adjustable Parameters

Edit these constants in the JavaScript section:

```javascript
// Physics tuning
this.k = 0.08;          // Spring stiffness (higher = snappier)
this.damping = 0.88;    // Air resistance (lower = more bouncy)
this.mass = 1.0;        // Point mass

// Rendering
const T_STEP = 0.02;           // Curve smoothness (lower = smoother)
const TANGENT_INTERVAL = 0.1;  // Tangent spacing
```

### Visual Customization

```javascript
// Colors
'#00d2ff'  // Curve color (cyan)
'#ff0055'  // Tangent color (pink)
'#111'     // Background
'#333'     // Control handles

// Styling
ctx.lineWidth = 4;      // Curve thickness
ctx.shadowBlur = 10;    // Glow intensity
```

### Input Sensitivity

```javascript
// Mouse/Touch influence
const shiftX = inputOffset.x * 0.8;  // Change 0.8 to adjust sensitivity

// Gyroscope amplification
inputOffset.x = tiltX * 10;  // Change 10 to adjust tilt response
```

## 🔧 Technical Details

### Performance
- **Target FPS**: 60
- **Canvas Resolution**: Native device resolution
- **Integration Method**: Semi-implicit Euler
- **No External Dependencies**: Pure vanilla JavaScript

### Browser Compatibility

| Feature | Support |
|---------|---------|
| Canvas 2D | All modern browsers |
| Touch Events | iOS, Android, Windows |
| Device Orientation | iOS 13+ (with permission), Android 5+ |
| Responsive Design | All screen sizes |

### Mobile Sensor Permissions

**iOS 13+**: Requires explicit user permission
```javascript
DeviceOrientationEvent.requestPermission()
```

**Android**: Auto-granted, no permission needed

## 🎨 Use Cases

- **Educational Tool**: Teaching Bézier curves and calculus concepts
- **UI/UX Prototyping**: Experimenting with curve-based animations
- **Physics Demonstrations**: Visualizing spring-damper systems
- **Interactive Art**: Creating generative, responsive visuals
- **Mobile Sensor Testing**: Validating device orientation APIs

## 🐛 Troubleshooting

### Curve doesn't respond to tilting (iOS)
- Make sure you tapped "Enable Sensors (iOS)" button
- Check browser settings allow motion/orientation access
- Must be served over HTTPS or localhost

### Performance issues
- Reduce `T_STEP` sample rate (increase value)
- Decrease `TANGENT_INTERVAL` density (increase value)
- Disable grid rendering in `drawGrid()` function

### Curve too sensitive/stiff
- Adjust `k` (spring stiffness) value
- Modify `damping` coefficient
- Change input sensitivity multipliers (0.8, 10)

## 📚 Learning Resources

### Bézier Curves
- [Bézier Curves Primer](https://pomax.github.io/bezierinfo/) by Pomax
- [Cubic Bézier on Wikipedia](https://en.wikipedia.org/wiki/B%C3%A9zier_curve)

### Physics Simulation
- [Spring Physics](https://www.ryanjuckett.com/damped-springs/)
- [Game Physics Tutorial](https://gafferongames.com/post/integration_basics/)

### Canvas API
- [MDN Canvas Tutorial](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial)
- [HTML5 Canvas Deep Dive](https://joshondesign.com/p/books/canvasdeepdive/toc.html)

## 🔮 Future Enhancements

- [ ] Add preset curve shapes (S-curve, wave, etc.)
- [ ] Export curve data as SVG path
- [ ] Multiple simultaneous curves with collision
- [ ] Audio-reactive mode using Web Audio API
- [ ] Recording/playback of interactions
- [ ] Curvature visualization
- [ ] Variable number of control points (quintic, etc.)
- [ ] WebGL acceleration for complex scenes

## 📄 License

This project is open source and available for educational and commercial use.

## 🙏 Acknowledgments

- Mathematical formulations from Bézier curve theory
- Physics simulation inspired by game engine dynamics
- Visual design following modern neon aesthetic principles

## 📞 Contact

For questions, suggestions, or bug reports, please open an issue in the repository.

---

**Made with ❤️ and mathematics** | Last Updated: December 2025
