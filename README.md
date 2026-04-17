# Lotka-Volterra Predator-Prey Interactive Demo

一个基于 HTML5 和 JavaScript 的交互式科学可视化项目，用于演示 Lotka-Volterra 捕食者-猎物系统的动态演化。  
An interactive scientific visualization built with HTML5 and JavaScript to demonstrate the dynamics of the Lotka-Volterra predator-prey system.

## Features | 核心特性

- RK4 numerical solver (4th-order Runge-Kutta) for stable and accurate simulation.
- Triple visualization views:
  - Time Series chart for prey/predator population changes.
  - Phase Portrait for system trajectory and cyclic behavior.
  - Spatial Agents canvas animation for a micro-level visual mapping.
- Responsive UI with real-time parameter controls.
- Live model tuning for `alpha`, `beta`, `delta`, and `gamma`.

## Quick Start | 快速开始

1. Clone or download this repository.  
   克隆或下载本仓库。
2. Open `index.html` in a modern browser (Chrome, Edge, Safari).  
   使用现代浏览器直接打开 `index.html`。
3. Adjust parameters in the left control panel and observe all visualizations update in real time.  
   调整左侧参数滑块，实时观察右侧可视化变化。

## Mathematical Model | 数学模型

The simulation follows the Lotka-Volterra equations:

1. `dx/dt = alpha * x - beta * x * y`
2. `dy/dt = delta * x * y - gamma * y`

Where:

- `alpha`: prey birth rate
- `beta`: predation rate
- `delta`: predator reproduction efficiency
- `gamma`: predator death rate

对应中文说明：

- `alpha`：猎物自然出生率
- `beta`：捕食效率
- `delta`：捕食者繁殖效率
- `gamma`：捕食者自然死亡率

## Tech Stack | 技术栈

- Vanilla JavaScript
- Tailwind CSS (CDN)
- Chart.js (CDN)
- HTML5 Canvas
- RK4 numerical integration

## License | 开源协议

This project is open-sourced under the [MIT License](LICENSE).  
本项目基于 [MIT License](LICENSE) 开源。
