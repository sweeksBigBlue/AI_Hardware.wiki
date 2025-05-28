# Final Project

Answer the Heilmeier Question:
1. What are you trying to do? Articulate your objectives using absolutely no jargon.
   NeRF (Neural Radiance Fields) is the ability to generate a 3D image from a sparsely populated 2D image per ChatGPT and online resources.
   These images are classified as "photorealistic" (meaning they look like an actual camera image) and are constructed used DNN or NN.
2. How is it done today, and what are the limits of current practice?
   Hardware accelerators have been attempted. I don't see anything (as of today) using analog computing or analog mediums like mem-resistors.
   I would like to explore that area of tooling if I can.
3. What is new in your approach and why do you think it will be successful?
   I propose that the MLP network that does the calculation based on the training data is that of an analog accelerator. This can be transistor
   ICs but could use wave guides via photon technology or mem-resistors that can naturally solve these integrals. Specifically, I am willing to
   take small or useful hits to accuracy for faster processing speed that does not require memory access. How I do this? I don't know. But I want
   to reduce speed and the memory footprint with my analog system.
4. Who cares? If you are successful, what difference will it make?
   I want to see my research to expand the education and research fields. I want people to take an atom and 3D render it for students to study.
   I want to move mathematics and science education to the 21st 
5. What are the risks?
   There is a real risk that analog or analog medium acceleration isn't easily possible or demonstratable. It may also not meaningfully speed up
   processing speed while reducing power. If the photon, mem-resistor, or analog compute requires high power demands (as we will need an ADC/DAC network)
   it is possible this can not only fail to meet the metrics but to be manufactured.
6. How much will it cost?
   This will have the same overhead cost of making any ASIC. It will be extremely expensive on the first runs with reduced cost over time.
7. How long will it take?
   Goal is to have a bread-board prototype of the MLP network in some sort of analog or physical simulator by the end of week 11. A PoC breadboard
   would be the most ideal solution for me personally, but I am unaware of how I can do those weight multiplications or show that this is what the
   work is producing.
8 What are the mid-term and final “exams” to check for success?
   Mid-term check: have a benchmark of the software with a rough draft of the accelerator with diagrams and black boxes
   Final exam: demonstrate improvements greater than 0.5% for power or processing speed for inference. Ideally for both. This will be at the MLP so
               measurements need to isolate processing costs. Accuracy needs to be within 10% for me to consider this a success.

So for this project I decided to do the NeRF algorithm that is described here: https://arxiv.org/abs/2003.08934

We also see the Neural Radiance Fields as described here: https://www.matthewtancik.com/nerf

So I have now chosen what I want to work on, that is the NeRF, but what is it exactly. Lets turn to ChatGPT and see what it has to say.

"Can you give me a detailed summary (including math and diagrams) of the paper "NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis""

From this we get the following information based on the original NeRF paper that was provided to us by the algorithm. It was important to me to help me
pick out some key points. The reason for this question is because we want to get to designing and prototyping a NeRF algorithm quickly and what it can
provide for us, so we would like to understand the basics of the algorithm and its workings as quickly as possible. So here is what it responded
with:

```text
"NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis" introduces a novel method for synthesizing photorealistic novel views of complex scenes by representing them as continuous volumetric functions, termed Neural Radiance Fields (NeRF). This approach utilizes a fully-connected deep neural network to model the volumetric scene function, enabling the rendering of images from arbitrary viewpoints with high fidelity.
Department of Computer Science
+8
ACM Digital Library
+8
SpringerLink
+8
[matthewtancik.com](https://www.matthewtancik.com/nerf?utm_source=chatgpt.com)

Core Concept: Neural Radiance Field (NeRF)

NeRF models a scene using a multi-layer perceptron (MLP) that maps a 5D input—comprising a 3D spatial location 
(
𝑥
,
𝑦
,
𝑧
)
(x,y,z) and a 2D viewing direction 
(
𝜃
,
𝜙
)
(θ,ϕ)—to an output that predicts the volume density 
𝜎
σ at that point and the RGB color 
(
𝑟
,
𝑔
,
𝑏
)
(r,g,b) observed from that direction. The volume density 
𝜎
σ indicates how much light is absorbed at a point, while the RGB color represents the emitted radiance. This formulation allows NeRF to capture complex scene geometry and view-dependent appearance.
Wikipedia
+2
Papers with Code
+2
matthewtancik.com
+2
Wikipedia
+2
arXiv
+2
Wikipedia
+2

Volume Rendering

To synthesize an image from a specific viewpoint, NeRF employs volume rendering techniques. For each pixel in the target image, a ray is cast from the camera's center through the pixel into the scene. Points are sampled along this ray, and the MLP predicts the volume density and color at each point. The final pixel color is computed by integrating these values along the ray, accounting for the accumulated transmittance and emitted radiance. This integration is performed using the following equation:
matthewtancik.com
+2
Wikipedia
+2
sgvr.kaist.ac.kr
+2
[Medium](https://medium.com/data-science/a-12-step-visual-guide-to-understanding-nerf-representing-scenes-as-neural-radiance-fields-24a36aef909a?utm_source=chatgpt.com)
sgvr.kaist.ac.kr
+4
Wikipedia
+4
arXiv
+4

𝐶
(
𝑟
)
=
∫
𝑡
𝑛
𝑡
𝑓
𝑇
(
𝑡
)
⋅
𝜎
(
𝑟
(
𝑡
)
)
⋅
𝑐
(
𝑟
(
𝑡
)
,
𝑑
)
 
𝑑
𝑡
,
C(r)=∫ 
t 
n
​
 
t 
f
​
 
​
 T(t)⋅σ(r(t))⋅c(r(t),d)dt,

where 
𝑇
(
𝑡
)
=
exp
⁡
(
−
∫
𝑡
𝑛
𝑡
𝜎
(
𝑟
(
𝑠
)
)
 
𝑑
𝑠
)
T(t)=exp(−∫ 
t 
n
​
 
t
​
 σ(r(s))ds) represents the accumulated transmittance from the ray origin to point 
𝑡
t, and 
𝑟
(
𝑡
)
=
𝑜
+
𝑡
𝑑
r(t)=o+td denotes the 3D position along the ray defined by origin 
𝑜
o and direction 
𝑑
d.

Training Process

NeRF is trained using a set of input images with known camera poses. The network optimizes its parameters by minimizing the difference between the rendered images and the ground truth images. This optimization is facilitated by the differentiable nature of the volume rendering process, allowing gradients to be backpropagated through the network to update its weights.
Communications of the ACM
+7
Department of Computer Science
+7
SpringerLink
+7
[sgvr.kaist.ac.kr](https://sgvr.kaist.ac.kr/~sungeui/GCG_S22/Student_Presentations/CS580_PaperPresentation_dgkim.pdf?utm_source=chatgpt.com)

Hierarchical Sampling

To efficiently allocate computational resources and improve rendering quality, NeRF employs a hierarchical sampling strategy. Initially, a coarse network samples points uniformly along each ray to obtain a rough estimate of the scene's structure. Subsequently, a fine network focuses sampling on regions with higher variance or complexity, as indicated by the coarse network, allowing for more detailed and accurate rendering of intricate scene elements.
arXiv
+3
arXiv
+3
sgvr.kaist.ac.kr
+3

Positional Encoding

To enable the MLP to learn high-frequency details and represent fine structures within the scene, NeRF utilizes positional encoding. This technique maps the input coordinates into a higher-dimensional space using a series of sinusoidal functions, effectively allowing the network to capture high-frequency variations in color and geometry.
[Wikipedia](https://en.wikipedia.org/wiki/Neural_radiance_field?utm_source=chatgpt.com)

Results and Applications

NeRF demonstrates state-of-the-art performance in novel view synthesis, producing images with superior detail and realism compared to prior methods. It effectively captures complex geometries and view-dependent effects such as specular reflections and translucency. Applications of NeRF span various domains, including virtual reality, augmented reality, and realistic scene reconstruction from photographic inputs.
matthewtancik.com
+7
arXiv
+7
arXiv
+7
Wikipedia
+1
WIRED
+1

For a more comprehensive understanding and visual illustrations of NeRF's architecture and results, you may refer to the original paper: 
[arXiv](https://arxiv.org/abs/2003.08934?utm_source=chatgpt.com)
```