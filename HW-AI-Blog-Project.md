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

## Neural Radiance Fields

So for this project I decided to do the NeRF algorithm that is described here: https://arxiv.org/abs/2003.08934

We also see the Neural Radiance Fields as described here: https://www.matthewtancik.com/nerf

For my NeRF algorithm I'm going to target an embedded device for educational purposes. I want to be able to make a system that can be given to students
(think a chemistry or history class) where an educator can take images of something they want to help guide students through learning and with some
sort of 3D viewer (tablet, occulus, phone) they can guide a student through a 3D rendering for educational purposes. NeRF seems the most promising in
these regards, and thus what I would like to use.

So I have now chosen what I want to work on, that is the NeRF, but what is it exactly. Lets turn to ChatGPT and see what it has to say.

"Can you give me a detailed summary (including math and diagrams) of the paper "NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis""

From this we get the following information based on the original NeRF paper that was provided to us by the algorithm. It was important to me to help me
pick out some key points. The reason for this question is because we want to get to designing and prototyping a NeRF algorithm quickly and what it can
provide for us, so we would like to understand the basics of the algorithm and its workings as quickly as possible. So here is what it responded
with:

![Explanation 1](https://github.com/user-attachments/assets/11550ef4-fb54-4ccd-b837-4fe5935e57a8)
![Explanation 2](https://github.com/user-attachments/assets/0865ffca-d620-4fc5-96af-1b5c30616a9b)
![Explanation 3](https://github.com/user-attachments/assets/ea87c956-b982-4f72-aef3-6f7701bcc935)
![Explanation 4](https://github.com/user-attachments/assets/2a2687ff-256f-4942-ab25-38b788cb76f7)

Okay, this looks good. In one of the early weekly challenges we presented code to ChatGPT we asked it to analyze some Python code and to help identify
where the bottlenecks would be for the Frozen Lake problem. We are also going to do actual profiling here (probably with PyTorch) but lets ask ChatGPT
what it thinks the bottlenecks will be based on the paper. Lets see what it will show us. We can use this for comparison later when we are comparing
our actual results.

"What bottlenecks are identified in this paper?"

ChatGPT gave us the following 6 examples of what the possible bottlenecks are for NeRF based on the original paper:
![BN Assumption 1](https://github.com/user-attachments/assets/3c395c25-bfbf-40a7-8cb5-622a7681f828)
![BN Assumption 2](https://github.com/user-attachments/assets/f4e2fad0-3967-4aff-8500-f2972dad9cfc)
![BN Assumption 3](https://github.com/user-attachments/assets/da779c52-665d-4af0-8c71-e9153fcea42a)
![BN Assumption 4](https://github.com/user-attachments/assets/8b3ef231-3d7b-4b06-942a-6f3d6bde71b0)
![BN Assumption 5/6](https://github.com/user-attachments/assets/3f2bb158-f50c-4158-b023-d5dc755ea23d)

We can see it identifies some interesting assumptions, but it sems the first two assumptions are the most likely to appear in our benchmarking and when
we run an algorithm. Because this algorithm requires some serious firepower in terms of camera angles, I'm uncertain if I will be able to do that or if
I will do a simple subset where I assume a static camera angle (which does remove some of the dynamism of our system). But we will keep track of this and
see how well ChatGPTs assumption for the possible bottlenecks are.

Before I begin with the software and the software benchmarking however, I want to start thinking about what I would do with the project. I originally
planned doing a simple ASIC, but after hearing Christof talking about some non-traditional solutions I think that would be more fun. Specifically, I 
believe doing a project focused on analog devices would be really fun as I don't get to do that much anymore. So, with that in mind, lets ask ChatGPT
what it thinks are possible acceleration models we can do with this.

"Could analog hardware solutions solve the MLP sampling problem?"

From the answer we get from ChatGPT we can do a couple of things, we can do analog computers with op-amps or do memristor Compute-in-Memory (CIM)
calculations to answer this question. This should theoretically speed up timing and reduce power consumption compared to that of a traditional GPU.
There are trade-offs however, NeRF relies on high fidelity so noise and imprecision can lead to more grainy images than a GPU imaging method, it makes
flexibility much more difficult to solve and also adds in additional overhead if you want to reprogram it or not use static images to "freeze" the
training in hardware. We also are not removing the training model with this implementation, so it is important to remember this and understand that I
wont be solving the entire NeRF problem, but a small subset (which according to ChatGPT is the inference problem of the MLP).

Okay, I think we have a problem set here, lets begin coding away and get a simple algorithm setup and lets start adding in profiling. I think we have
a good understanding of where we are and what we want, but now we need to actually start building something.

"Can you please find me some NeRF repos in python of the algorithm itself?"

Well, this rendered less than ideal results (and by that I mean bad results).

![Already Made NeRF algorithms](https://github.com/user-attachments/assets/87df1b49-ead5-4fb8-ab7c-c4d70b14e5a8)

We see here that it gives us some algorithms! Woo! However, when I expect those they aren't what we want. For a couple of reasons. Firstly, a lot of
these libraries are pretty old. This means that we would need to pull in pretty out of date libraries (like PyTorch 1 even though it is now on major
version 2). This isn't going to give us reliable data or data that I want. So okay, we don't want that since we really want to see how our analog/digital
solution compares. Secondly, these require usually a 3rd party library like Blender which is heavy and make replication of anyone wanting to run my
code very expensive and unfairly complex. We don't want that. Also, in classic ChatGPT fashion half the links aren't real. So, can't do this. I will
try my own simple 2D NeRF algorithm with ChatGPTs help. But before I do that, I have a few questions for ChatGPT so I can get some better understanding
of what I'm doing and how this works.

"How does the MLP work in NeRF?"

I would try to describe the output of ChatGPT, but that is probably less than just giving what it provides. Below are some of the things it says and
provides for what the MLP is actually doing (remember that when we asked about the analog solution that ChatGPT said that the MLP would be the best
area to speed up).

![What NeRF MLP Does](https://github.com/user-attachments/assets/e72ff700-08c3-49e2-8520-1e45f5dbfd11)
![MLP structure for NeRF](https://github.com/user-attachments/assets/6600083e-e603-44ea-ad55-0132cdb2196d)
![MLP architecture](https://github.com/user-attachments/assets/a342d4f4-0412-42a8-a9e4-911f73fc19a7)
```text
(x, y, z) ─→ [PE] ─→ MLP ─→ σ (density)
                         └──→ feature ─→ concat(dir) ─→ [PE] ─→ RGB
```

Okay, so we can see that the MLP does take a lot of passes (8 passes though our simplified version will only have 4) and we can now observe that we
have to do encoding. So this could also be a possibility for acceleration in an analog sense. We can see that we take in the (x,y,z) coordinates along
with the (theta,phi) for the camera angles. This outputs the RGB values and opacity (sigma). So I know what it is doing, so that is good that it isn't
just a black box I'm are trying to decipher. I'll need to keep this in mind while I continue to create my chiplet.

Next I want to know how the heck we can benchmark this thing. I've never done benchmarking for AI (let alone most other kind of workloads). So I want
to see what to expect. Maybe there are more questions I need to ask and understand before I just start jumping into creating the system.

"How can I benchmark the NeRF algorithm?"

Of course, ChatGPT could not give me a straight answer. Instead it gave a list of possible things that can be considered for profiling the algorithm.
Benchmarking NeRF involves evaluating how well it performs in terms of:

Rendering quality (accuracy of synthesized views),

Training and inference speed (compute cost),

Memory usage, and

Hardware-specific performance (e.g., GPU vs FPGA vs CPU).

Here’s a practical guide to benchmarking NeRF from research, engineering, and deployment perspectives.

I don't really care about the rendering quality as I'm accelerating the algorithm, not improving it. I do care about inference speed but training
speed I think would stay on a GPU for my specific goal (an embedded educational device). Memory and HW specific performances are exactly what I'm
looking for though. Again ChatGPT talks about using a 3rd Party rendering engine to help best benchmark NeRF, but I am not worried about this part
(and seems to be what ChatGPT is the most obsessed with which is understandable as that is what NeRF really focuses on in the original paper I had
it read).

Okay, this question was nice but didn't give any particularly useful information that I wanted. It didn't give me any capabilities on how to do it or
what technologies are available to do this. However, Dr. Christof in our class did give me ideas on how to do it. So, I've answered the questions for
my curiosity and think I can do some analysis on the output ChatGPT gives me. So lets start!

## Software

"Can we possibly create a modern, simple, implementation of NeRF in python?"

ChatGPT agrees to do this for me and asks me if I'd like a modular or single file. It also shows me what I need to install to run it. I say I prefer a
modular version of it. It then provides me with a modular version of my first PyTorch module.

```bash
pip install torch torchvision matplotlib imageio
```

```python
# Directory: modern_nerf

# File: model/positional_encoding.py
import torch
import torch.nn as nn
import math

class PositionalEncoding(nn.Module):
    def __init__(self, num_freqs, include_input=True):
        super().__init__()
        self.include_input = include_input
        self.freq_bands = 2. ** torch.linspace(0, num_freqs - 1, num_freqs)

    def forward(self, x):
        out = [x] if self.include_input else []
        for freq in self.freq_bands:
            out.append(torch.sin(freq * x))
            out.append(torch.cos(freq * x))
        return torch.cat(out, dim=-1)


# File: model/nerf.py
import torch
import torch.nn as nn
from .positional_encoding import PositionalEncoding

class NeRF(nn.Module):
    def __init__(self, pos_dim=10, dir_dim=4):
        super().__init__()
        self.pos_enc = PositionalEncoding(pos_dim)
        self.dir_enc = PositionalEncoding(dir_dim)

        self.fc_pos = nn.Sequential(
            nn.Linear(pos_dim * 6 + 3, 256), nn.ReLU(),
            *[nn.Sequential(nn.Linear(256, 256), nn.ReLU()) for _ in range(4)]
        )
        self.fc_sigma = nn.Linear(256, 1)
        self.fc_feat = nn.Linear(256, 256)

        self.fc_dir = nn.Sequential(
            nn.Linear(dir_dim * 6 + 3 + 256, 128), nn.ReLU(),
            nn.Linear(128, 3)
        )

    def forward(self, x, d):
        x_encoded = self.pos_enc(x)
        d_encoded = self.dir_enc(d)

        h = self.fc_pos(x_encoded)
        sigma = self.fc_sigma(h)
        feat = self.fc_feat(h)
        h_rgb = torch.cat([feat, d_encoded], dim=-1)
        rgb = self.fc_dir(h_rgb)

        return torch.cat([rgb, sigma], dim=-1)


# File: utils/ray_utils.py
import torch

def get_rays(H, W, K, c2w):
    i, j = torch.meshgrid(
        torch.arange(W, dtype=torch.float32),
        torch.arange(H, dtype=torch.float32),
        indexing='ij')
    dirs = torch.stack([(i - K[0][2]) / K[0][0],
                        (j - K[1][2]) / K[1][1],
                        torch.ones_like(i)], -1)
    rays_d = torch.sum(dirs[..., None, :] * c2w[:3, :3], -1)
    rays_o = c2w[:3, 3].expand(rays_d.shape)
    return rays_o, rays_d


# File: render/volume_rendering.py
import torch

def volume_rendering(rgb_sigma, z_vals):
    dists = z_vals[..., 1:] - z_vals[..., :-1]
    dists = torch.cat([dists, 1e10 * torch.ones_like(dists[..., :1])], -1)
    rgb = rgb_sigma[..., :3]
    sigma = rgb_sigma[..., 3]
    alpha = 1. - torch.exp(-sigma * dists)
    weights = alpha * torch.cumprod(torch.cat([torch.ones_like(alpha[..., :1]), 1. - alpha + 1e-10], -1), -1)[..., :-1]
    rgb_map = (weights[..., None] * rgb).sum(dim=-2)
    return rgb_map


# File: train.py
import torch
import torch.nn.functional as F
import matplotlib.pyplot as plt
from model.nerf import NeRF
from render.volume_rendering import volume_rendering

# Dummy DataLoader (replace with actual scene dataset)
rays_o = torch.randn(1024, 3)
rays_d = torch.randn(1024, 3)
z_vals = torch.linspace(0., 1., steps=64).expand(1024, 64)
sample_pts = rays_o[..., None, :] + rays_d[..., None, :] * z_vals[..., :, None]
sample_dirs = rays_d[..., None, :].expand(-1, 64, -1)
target_rgb = torch.rand(1024, 3)

# Training Loop
nerf = NeRF()
optimizer = torch.optim.Adam(nerf.parameters(), lr=5e-4)

for i in range(1000):
    rgb_sigma = nerf(sample_pts.reshape(-1, 3), sample_dirs.reshape(-1, 3)).reshape(1024, 64, 4)
    rgb_map = volume_rendering(rgb_sigma, z_vals)
    loss = F.mse_loss(rgb_map, target_rgb)

    optimizer.zero_grad()
    loss.backward()
    optimizer.step()

    if i % 100 == 0:
        print(f"Step {i}, Loss: {loss.item():.4f}")
        # Visualization of rendered RGB
        plt.imshow(rgb_map.reshape(32, 32, 3).detach().cpu().numpy())
        plt.title(f"Step {i}")
        plt.axis('off')
        plt.savefig(f"render_step_{i}.png")
        plt.close()
```

Okay, so I try running this on my works VI machine with a 2080 RTX to disastrous failures. I could create a bash script and possibly come up with a good
file scheme for my repository but that doesn't quite seem like what I want. After running this for about ~2 hours I decide I need to go to a better
direction.

"Can you re-do this in one file so I can more easily prototype this. Also explain how I run the file please"

Which provides me the following python script:

```python

import torch
import torch.nn as nn
import torch.nn.functional as F
import matplotlib.pyplot as plt

# -------- Positional Encoding --------
class PositionalEncoding(nn.Module):
    def __init__(self, num_freqs, include_input=True):
        super().__init__()
        self.include_input = include_input
        self.freq_bands = 2. ** torch.linspace(0, num_freqs - 1, num_freqs)

    def forward(self, x):
        out = [x] if self.include_input else []
        for freq in self.freq_bands:
            out.append(torch.sin(freq * x))
            out.append(torch.cos(freq * x))
        return torch.cat(out, dim=-1)

# -------- NeRF MLP --------
class NeRF(nn.Module):
    def __init__(self, pos_dim=10, dir_dim=4):
        super().__init__()
        self.pos_enc = PositionalEncoding(pos_dim)
        self.dir_enc = PositionalEncoding(dir_dim)

        self.fc_pos = nn.Sequential(
            nn.Linear(pos_dim * 6 + 3, 256), nn.ReLU(),
            *[nn.Sequential(nn.Linear(256, 256), nn.ReLU()) for _ in range(4)]
        )
        self.fc_sigma = nn.Linear(256, 1)
        self.fc_feat = nn.Linear(256, 256)

        self.fc_dir = nn.Sequential(
            nn.Linear(dir_dim * 6 + 3 + 256, 128), nn.ReLU(),
            nn.Linear(128, 3)
        )

    def forward(self, x, d):
        x_encoded = self.pos_enc(x)
        d_encoded = self.dir_enc(d)
        h = self.fc_pos(x_encoded)
        sigma = self.fc_sigma(h)
        feat = self.fc_feat(h)
        h_rgb = torch.cat([feat, d_encoded], dim=-1)
        rgb = self.fc_dir(h_rgb)
        return torch.cat([rgb, sigma], dim=-1)

# -------- Volume Rendering --------
def volume_rendering(rgb_sigma, z_vals):
    dists = z_vals[..., 1:] - z_vals[..., :-1]
    dists = torch.cat([dists, 1e10 * torch.ones_like(dists[..., :1])], -1)
    rgb = rgb_sigma[..., :3]
    sigma = rgb_sigma[..., 3]
    alpha = 1. - torch.exp(-sigma * dists)
    weights = alpha * torch.cumprod(torch.cat([torch.ones_like(alpha[..., :1]), 1. - alpha + 1e-10], -1), -1)[..., :-1]
    rgb_map = (weights[..., None] * rgb).sum(dim=-2)
    return rgb_map

# -------- Training Loop (with Visualization) --------
def train_nerf():
    rays_o = torch.randn(1024, 3)
    rays_d = torch.randn(1024, 3)
    z_vals = torch.linspace(0., 1., steps=64).expand(1024, 64)
    sample_pts = rays_o[..., None, :] + rays_d[..., None, :] * z_vals[..., :, None]
    sample_dirs = rays_d[..., None, :].expand(-1, 64, -1)
    target_rgb = torch.rand(1024, 3)

    nerf = NeRF()
    optimizer = torch.optim.Adam(nerf.parameters(), lr=5e-4)

    for i in range(1000):
        rgb_sigma = nerf(sample_pts.reshape(-1, 3), sample_dirs.reshape(-1, 3)).reshape(1024, 64, 4)
        rgb_map = volume_rendering(rgb_sigma, z_vals)
        loss = F.mse_loss(rgb_map, target_rgb)

        optimizer.zero_grad()
        loss.backward()
        optimizer.step()

        if i % 100 == 0:
            print(f"Step {i}, Loss: {loss.item():.4f}")
            img = rgb_map.reshape(32, 32, 3).detach().cpu().numpy()
            plt.imshow(img)
            plt.title(f"Rendered Step {i}")
            plt.axis('off')
            plt.savefig(f"render_step_{i}.png")
            plt.close()

if __name__ == "__main__":
    train_nerf()
```
I now have this, so I ask what the output should actually look like? No good analyzing a script and running it if we have no idea what it is acutally
producing. And I am not 100% clear on what I am seeing, so I need to make sure I understand.

![NeRF simple script output](https://github.com/user-attachments/assets/bc9fb0a5-c556-424e-8c79-080607e9818f)

So I should be seeing simple generated images (RGB, black and white, or gray scale) that starts off very fuzzy and becomes more and more clear through
each rendering pass of the inference stage. Simple enough for us to benchmark and understand, but mostly we are using this rendering output as a way
for us to visually check that the script is doing what we expect.

But does this actually run on a GPU? We should probably ask and find that out, because if it doesn't that is a problem as I want to compare my work
against that of a modern GPU and not simply that of a CPU.
![GPU usage response](https://github.com/user-attachments/assets/389fcb93-807b-4ea6-adb8-0a88297eccf4)

But it does give advice for how we can make it possible for the GPU to be active in the actual python script I was provided with.
```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
print(f"Using device: {device}")
```
```python
# Initialize model
nerf = NeRF().to(device)

# Generate dummy data on the right device
rays_o = torch.randn(1024, 3).to(device)
rays_d = torch.randn(1024, 3).to(device)
z_vals = torch.linspace(0., 1., steps=64).expand(1024, 64).to(device)
sample_pts = rays_o[..., None, :] + rays_d[..., None, :] * z_vals[..., :, None]
sample_dirs = rays_d[..., None, :].expand(-1, 64, -1)
target_rgb = torch.rand(1024, 3).to(device)
```
```python
img = rgb_map.reshape(32, 32, 3).detach().cpu().numpy()
```

Wonderful, but I'm lazy and what is the point of having an LLM in this class if to not have it do all my work! (Joking mostly). So I ask it to add
this to the python script it gave me and it produces this.
```python

import torch
import torch.nn as nn
import torch.nn.functional as F
import matplotlib.pyplot as plt

# -------- Positional Encoding --------
class PositionalEncoding(nn.Module):
    def __init__(self, num_freqs, include_input=True):
        super().__init__()
        self.include_input = include_input
        self.freq_bands = 2. ** torch.linspace(0, num_freqs - 1, num_freqs)

    def forward(self, x):
        out = [x] if self.include_input else []
        for freq in self.freq_bands:
            out.append(torch.sin(freq * x))
            out.append(torch.cos(freq * x))
        return torch.cat(out, dim=-1)

# -------- NeRF MLP --------
class NeRF(nn.Module):
    def __init__(self, pos_dim=10, dir_dim=4):
        super().__init__()
        self.pos_enc = PositionalEncoding(pos_dim)
        self.dir_enc = PositionalEncoding(dir_dim)

        self.fc_pos = nn.Sequential(
            nn.Linear(pos_dim * 6 + 3, 256), nn.ReLU(),
            *[nn.Sequential(nn.Linear(256, 256), nn.ReLU()) for _ in range(4)]
        )
        self.fc_sigma = nn.Linear(256, 1)
        self.fc_feat = nn.Linear(256, 256)

        self.fc_dir = nn.Sequential(
            nn.Linear(dir_dim * 6 + 3 + 256, 128), nn.ReLU(),
            nn.Linear(128, 3)
        )

    def forward(self, x, d):
        x_encoded = self.pos_enc(x)
        d_encoded = self.dir_enc(d)
        h = self.fc_pos(x_encoded)
        sigma = self.fc_sigma(h)
        feat = self.fc_feat(h)
        h_rgb = torch.cat([feat, d_encoded], dim=-1)
        rgb = self.fc_dir(h_rgb)
        return torch.cat([rgb, sigma], dim=-1)

# -------- Volume Rendering --------
def volume_rendering(rgb_sigma, z_vals):
    dists = z_vals[..., 1:] - z_vals[..., :-1]
    dists = torch.cat([dists, 1e10 * torch.ones_like(dists[..., :1])], -1)
    rgb = rgb_sigma[..., :3]
    sigma = rgb_sigma[..., 3]
    alpha = 1. - torch.exp(-sigma * dists)
    weights = alpha * torch.cumprod(torch.cat([torch.ones_like(alpha[..., :1]), 1. - alpha + 1e-10], -1), -1)[..., :-1]
    rgb_map = (weights[..., None] * rgb).sum(dim=-2)
    return rgb_map

# -------- Training Loop (with Visualization and GPU) --------
def train_nerf():
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
    print(f"Using device: {device}")

    rays_o = torch.randn(1024, 3).to(device)
    rays_d = torch.randn(1024, 3).to(device)
    z_vals = torch.linspace(0., 1., steps=64).expand(1024, 64).to(device)
    sample_pts = rays_o[..., None, :] + rays_d[..., None, :] * z_vals[..., :, None]
    sample_dirs = rays_d[..., None, :].expand(-1, 64, -1)
    target_rgb = torch.rand(1024, 3).to(device)

    nerf = NeRF().to(device)
    optimizer = torch.optim.Adam(nerf.parameters(), lr=5e-4)

    for i in range(1000):
        rgb_sigma = nerf(sample_pts.reshape(-1, 3), sample_dirs.reshape(-1, 3)).reshape(1024, 64, 4)
        rgb_map = volume_rendering(rgb_sigma, z_vals)
        loss = F.mse_loss(rgb_map, target_rgb)

        optimizer.zero_grad()
        loss.backward()
        optimizer.step()

        if i % 100 == 0:
            print(f"Step {i}, Loss: {loss.item():.4f}")
            img = rgb_map.reshape(32, 32, 3).detach().cpu().numpy()
            plt.imshow(img)
            plt.title(f"Rendered Step {i}")
            plt.axis('off')
            plt.savefig(f"render_step_{i}.png")
            plt.close()

if __name__ == "__main__":
    train_nerf()
```

This, ended up not working. In fact, this led down a very long and painful path where I tried to: clamp the GPU, added in my own image generated by
ChatGPT to use for the rendering and the nerfing, and getting to a simple algorithm that can clamp, load the image, and generate error output for what
is going on with the refinement passes. This would take most of the class to write-up as I spent 3 days fighting with this getting me nowhere quick for
what I actually wanted to do. These scripts can be found in my `failed_attempts` folder under the `proj/sw/` directories. But to speed up this and
prevent a reader from having to wade through too much failure, I'm going to jump ahead to my actual passing attempts.

After much arguing with ChatGPT I got it too produce a script that generates a simple random white circle with a black boarder that gets more and more
clear with each rendering path.
```python

import torch
import torch.nn as nn
import torch.nn.functional as F
import matplotlib.pyplot as plt

# -------- Positional Encoding --------
class PositionalEncoding(nn.Module):
    def __init__(self, num_freqs, include_input=True):
        super().__init__()
        self.include_input = include_input
        self.freq_bands = 2. ** torch.linspace(0, num_freqs - 1, num_freqs)

    def forward(self, x):
        out = [x] if self.include_input else []
        for freq in self.freq_bands:
            out.append(torch.sin(freq * x))
            out.append(torch.cos(freq * x))
        return torch.cat(out, dim=-1)

# -------- NeRF MLP --------
class NeRF(nn.Module):
    def __init__(self, pos_dim=10, dir_dim=4):
        super().__init__()
        self.pos_enc = PositionalEncoding(pos_dim)
        self.dir_enc = PositionalEncoding(dir_dim)

        self.fc_pos = nn.Sequential(
            nn.Linear(pos_dim * 6 + 3, 256), nn.ReLU(),
            *[nn.Sequential(nn.Linear(256, 256), nn.ReLU()) for _ in range(4)]
        )
        self.fc_sigma = nn.Linear(256, 1)
        self.fc_feat = nn.Linear(256, 256)

        self.fc_dir = nn.Sequential(
            nn.Linear(dir_dim * 6 + 3 + 256, 128), nn.ReLU(),
            nn.Linear(128, 3)
        )

    def forward(self, x, d):
        x_encoded = self.pos_enc(x)
        d_encoded = self.dir_enc(d)
        h = self.fc_pos(x_encoded)
        sigma = self.fc_sigma(h)
        feat = self.fc_feat(h)
        h_rgb = torch.cat([feat, d_encoded], dim=-1)
        rgb = self.fc_dir(h_rgb)
        return torch.cat([rgb, sigma], dim=-1)

# -------- Volume Rendering --------
def volume_rendering(rgb_sigma, z_vals):
    dists = z_vals[..., 1:] - z_vals[..., :-1]
    dists = torch.cat([dists, 1e10 * torch.ones_like(dists[..., :1])], -1)
    rgb = torch.sigmoid(rgb_sigma[..., :3])
    sigma = torch.clamp(rgb_sigma[..., 3], 0.0, 1e3)
    alpha = 1. - torch.exp(-sigma * dists)
    weights = alpha * torch.cumprod(torch.cat([torch.ones_like(alpha[..., :1]), 1. - alpha + 1e-10], -1), -1)[..., :-1]
    rgb_map = (weights[..., None] * rgb).sum(dim=-2)
    return rgb_map

# -------- Training --------
def train_nerf():
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
    print(f"Using device: {device}")

    H, W = 32, 32
    i, j = torch.meshgrid(torch.linspace(-1, 1, W), torch.linspace(-1, 1, H), indexing='ij')
    rays_o = torch.stack([i, j, torch.zeros_like(i)], dim=-1).reshape(-1, 3).to(device)
    rays_d = torch.tensor([0, 0, 1.0], device=device).expand(H * W, 3)

    # Structured function: target RGB is a radial gradient
    coords = rays_o[:, :2]
    radius = torch.sqrt((coords ** 2).sum(dim=-1, keepdim=True))
    target_rgb = torch.sigmoid(10 * (1 - radius)).expand(-1, 3).to(device)

    z_vals = torch.linspace(0., 1., steps=64).expand(H * W, 64).to(device)
    sample_pts = rays_o[..., None, :] + rays_d[..., None, :] * z_vals[..., :, None]
    sample_dirs = rays_d[..., None, :].expand(-1, 64, -1)

    nerf = NeRF().to(device)
    optimizer = torch.optim.Adam(nerf.parameters(), lr=5e-4, weight_decay=1e-6)

    for i in range(1000):
        rgb_sigma = nerf(sample_pts.reshape(-1, 3), sample_dirs.reshape(-1, 3)).reshape(H * W, 64, 4)
        rgb_map = volume_rendering(rgb_sigma, z_vals)
        loss = F.mse_loss(rgb_map, target_rgb)

        optimizer.zero_grad()
        loss.backward()
        optimizer.step()

        if i % 100 == 0:
            print(f"Step {i}, Loss: {loss.item():.4f}")
            img = rgb_map.reshape(H, W, 3).detach().cpu().numpy()
            plt.imshow(img)
            plt.title(f"Rendered Step {i}")
            plt.axis('off')
            plt.savefig(f"render_step_{i}.png")
            plt.close()

if __name__ == "__main__":
    train_nerf()
```

Okay, so we now have this, so lets get a simple profiling. Lets just start with a very simple profile. Lets just see how long this thing takes to run!

"Okay, now lets profile this! First how long does the entire system take minus generating graphs. I'd like code for this!"

Which provided the following code:
```python

import torch
import torch.nn as nn
import torch.nn.functional as F
import matplotlib.pyplot as plt
import time

# -------- Positional Encoding --------
class PositionalEncoding(nn.Module):
    def __init__(self, num_freqs, include_input=True):
        super().__init__()
        self.include_input = include_input
        self.freq_bands = 2. ** torch.linspace(0, num_freqs - 1, num_freqs)

    def forward(self, x):
        out = [x] if self.include_input else []
        for freq in self.freq_bands:
            out.append(torch.sin(freq * x))
            out.append(torch.cos(freq * x))
        return torch.cat(out, dim=-1)

# -------- NeRF MLP --------
class NeRF(nn.Module):
    def __init__(self, pos_dim=10, dir_dim=4):
        super().__init__()
        self.pos_enc = PositionalEncoding(pos_dim)
        self.dir_enc = PositionalEncoding(dir_dim)

        self.fc_pos = nn.Sequential(
            nn.Linear(pos_dim * 6 + 3, 256), nn.ReLU(),
            *[nn.Sequential(nn.Linear(256, 256), nn.ReLU()) for _ in range(4)]
        )
        self.fc_sigma = nn.Linear(256, 1)
        self.fc_feat = nn.Linear(256, 256)

        self.fc_dir = nn.Sequential(
            nn.Linear(dir_dim * 6 + 3 + 256, 128), nn.ReLU(),
            nn.Linear(128, 3)
        )

    def forward(self, x, d):
        x_encoded = self.pos_enc(x)
        d_encoded = self.dir_enc(d)
        h = self.fc_pos(x_encoded)
        sigma = self.fc_sigma(h)
        feat = self.fc_feat(h)
        h_rgb = torch.cat([feat, d_encoded], dim=-1)
        rgb = self.fc_dir(h_rgb)
        return torch.cat([rgb, sigma], dim=-1)

# -------- Volume Rendering --------
def volume_rendering(rgb_sigma, z_vals):
    dists = z_vals[..., 1:] - z_vals[..., :-1]
    dists = torch.cat([dists, 1e10 * torch.ones_like(dists[..., :1])], -1)
    rgb = torch.sigmoid(rgb_sigma[..., :3])
    sigma = torch.clamp(rgb_sigma[..., 3], 0.0, 1e3)
    alpha = 1. - torch.exp(-sigma * dists)
    weights = alpha * torch.cumprod(torch.cat([torch.ones_like(alpha[..., :1]), 1. - alpha + 1e-10], -1), -1)[..., :-1]
    rgb_map = (weights[..., None] * rgb).sum(dim=-2)
    return rgb_map

# -------- Training with Timing --------
def train_nerf():
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
    print(f"Using device: {device}")

    H, W = 32, 32
    i, j = torch.meshgrid(torch.linspace(-1, 1, W), torch.linspace(-1, 1, H), indexing='ij')
    rays_o = torch.stack([i, j, torch.zeros_like(i)], dim=-1).reshape(-1, 3).to(device)
    rays_d = torch.tensor([0, 0, 1.0], device=device).expand(H * W, 3)

    coords = rays_o[:, :2]
    radius = torch.sqrt((coords ** 2).sum(dim=-1, keepdim=True))
    target_rgb = torch.sigmoid(10 * (1 - radius)).expand(-1, 3).to(device)

    z_vals = torch.linspace(0., 1., steps=64).expand(H * W, 64).to(device)
    sample_pts = rays_o[..., None, :] + rays_d[..., None, :] * z_vals[..., :, None]
    sample_dirs = rays_d[..., None, :].expand(-1, 64, -1)

    nerf = NeRF().to(device)
    optimizer = torch.optim.Adam(nerf.parameters(), lr=5e-4, weight_decay=1e-6)

    start = time.perf_counter()

    for i in range(1000):
        rgb_sigma = nerf(sample_pts.reshape(-1, 3), sample_dirs.reshape(-1, 3)).reshape(H * W, 64, 4)
        rgb_map = volume_rendering(rgb_sigma, z_vals)
        loss = F.mse_loss(rgb_map, target_rgb)

        optimizer.zero_grad()
        loss.backward()
        optimizer.step()

        if i % 100 == 0:
            print(f"Step {i}, Loss: {loss.item():.4f}")

    end = time.perf_counter()
    print(f"Total training time (no plots): {end - start:.2f} seconds")

if __name__ == "__main__":
    train_nerf()
```
And this give us the following timeout
![Timing](https://github.com/sweeksBigBlue/AI_Hardware/blob/main/proj/sw/total_time_profile.png)

So it takes us roughly 30 seconds to run the entire thing. This is good and all, but lets get some more concrete evidence on what this should look like.

"I would like this code now with Pytorch profiling so we can see how the entire system enteracts"

Giving us the following code:
```python

import torch
import torch.nn as nn
import torch.nn.functional as F
import matplotlib.pyplot as plt
from torch.profiler import profile, record_function, ProfilerActivity

# -------- Positional Encoding --------
class PositionalEncoding(nn.Module):
    def __init__(self, num_freqs, include_input=True):
        super().__init__()
        self.include_input = include_input
        self.freq_bands = 2. ** torch.linspace(0, num_freqs - 1, num_freqs)

    def forward(self, x):
        out = [x] if self.include_input else []
        for freq in self.freq_bands:
            out.append(torch.sin(freq * x))
            out.append(torch.cos(freq * x))
        return torch.cat(out, dim=-1)

# -------- NeRF MLP --------
class NeRF(nn.Module):
    def __init__(self, pos_dim=10, dir_dim=4):
        super().__init__()
        self.pos_enc = PositionalEncoding(pos_dim)
        self.dir_enc = PositionalEncoding(dir_dim)

        self.fc_pos = nn.Sequential(
            nn.Linear(pos_dim * 6 + 3, 256), nn.ReLU(),
            *[nn.Sequential(nn.Linear(256, 256), nn.ReLU()) for _ in range(4)]
        )
        self.fc_sigma = nn.Linear(256, 1)
        self.fc_feat = nn.Linear(256, 256)

        self.fc_dir = nn.Sequential(
            nn.Linear(dir_dim * 6 + 3 + 256, 128), nn.ReLU(),
            nn.Linear(128, 3)
        )

    def forward(self, x, d):
        x_encoded = self.pos_enc(x)
        d_encoded = self.dir_enc(d)
        h = self.fc_pos(x_encoded)
        sigma = self.fc_sigma(h)
        feat = self.fc_feat(h)
        h_rgb = torch.cat([feat, d_encoded], dim=-1)
        rgb = self.fc_dir(h_rgb)
        return torch.cat([rgb, sigma], dim=-1)

# -------- Volume Rendering --------
def volume_rendering(rgb_sigma, z_vals):
    dists = z_vals[..., 1:] - z_vals[..., :-1]
    dists = torch.cat([dists, 1e10 * torch.ones_like(dists[..., :1])], -1)
    rgb = torch.sigmoid(rgb_sigma[..., :3])
    sigma = torch.clamp(rgb_sigma[..., 3], 0.0, 1e3)
    alpha = 1. - torch.exp(-sigma * dists)
    weights = alpha * torch.cumprod(torch.cat([torch.ones_like(alpha[..., :1]), 1. - alpha + 1e-10], -1), -1)[..., :-1]
    rgb_map = (weights[..., None] * rgb).sum(dim=-2)
    return rgb_map

# -------- Training with Profiler (No TensorBoard Trace) --------
def train_nerf():
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
    print(f"Using device: {device}")

    nerf = NeRF().to(device)
    optimizer = torch.optim.Adam(nerf.parameters(), lr=5e-4, weight_decay=1e-6)

    # Optional warmup
    for _ in range(1):
        dummy_pts = torch.randn(32 * 32 * 64, 3).to(device)
        dummy_dirs = torch.randn(32 * 32 * 64, 3).to(device)
        _ = nerf(dummy_pts, dummy_dirs)

    with profile(
        activities=[ProfilerActivity.CPU, ProfilerActivity.CUDA],
        record_shapes=True,
        profile_memory=True,
        with_stack=True
    ) as prof:

        H, W = 32, 32
        i, j = torch.meshgrid(torch.linspace(-1, 1, W), torch.linspace(-1, 1, H), indexing='ij')
        rays_o = torch.stack([i, j, torch.zeros_like(i)], dim=-1).reshape(-1, 3).to(device)

        rays_d = torch.zeros(H * W, 3, device=device)
        rays_d[:, 2] = 1.0

        coords = rays_o[:, :2]
        radius = torch.sqrt((coords ** 2).sum(dim=-1, keepdim=True))
        target_rgb = torch.sigmoid(10 * (1 - radius)).expand(-1, 3).to(device)

        z_vals = torch.linspace(0., 1., steps=64).expand(H * W, 64).to(device)
        sample_pts = rays_o[..., None, :] + rays_d[..., None, :] * z_vals[..., :, None]
        sample_dirs = rays_d[..., None, :].expand(-1, 64, -1)

        for i in range(1000):
            with record_function("train_step"):
                rgb_sigma = nerf(sample_pts.reshape(-1, 3), sample_dirs.reshape(-1, 3)).reshape(H * W, 64, 4)
                rgb_map = volume_rendering(rgb_sigma, z_vals)
                loss = F.mse_loss(rgb_map, target_rgb)

                optimizer.zero_grad()
                loss.backward()
                optimizer.step()

            if i % 100 == 0:
                print(f"Step {i}, Loss: {loss.item():.4f}")

    print(prof.key_averages().table(sort_by="cuda_time_total", row_limit=10))

if __name__ == "__main__":
    train_nerf()
```

And the following output:

![NeRF profiled](https://github.com/sweeksBigBlue/AI_Hardware/blob/main/proj/sw/pytorch_profile.png)

So I have this information, but its my first time ever seeing this kind of profiling before, so lets ask ChatGPT what is going on why don't we.
So I gave it the image snippet above and asked it to explain to me what is happening here.

![Column Explanation](https://github.com/user-attachments/assets/d76b9df8-9365-44d1-b195-c3530f8bb270)

Okay so this is just profiling CPU % usage, total time usage, and memory usage. So the things I was advised we would be using by ChatGPT and
Professor Christof. What is more, it even explains why some memory usage is negative.

![Negative values](https://github.com/user-attachments/assets/7e032bc1-0ae5-47bb-9c50-0dff1485f363)

This seemed very convenient of an excuse to me and could be hallucinated, but according to the [PyTorch GitHub](https://github.com/pytorch/pytorch/issues/70028) this was a real issue. Further more, it gives us some examples on what the columns actually mean.

![Interpretation](https://github.com/user-attachments/assets/b31598ab-6819-4b56-90ad-5b2b9dc70609)

So now we see a way to interpret this data, how long things take, what percentage they use, and how to interpret memory. So we have this data now.
Okay, but before we move onto our accelerator, lets get a better graph for this.

"Can you give me a graph of this information to better represent it"

![PyTorch profiler graph](https://github.com/sweeksBigBlue/AI_Hardware/blob/main/proj/sw/pytorch_cuda_profile_summary.png)

And would you look at that. We can see matrix multiplication and MAC operations in the MLP take up the majority of our time! So, as we saw from the
ChatGPT analysis of the paper, this does seem to be our major bottleneck for our NeRF application (a simplified form here). So we know this is what is
causing our major issues along with memory transfer between the host and kernel. Now that we have that, lets attempt to fix this with hardware!

## Hardware
 
So, we have looked at the software section. Let us consider the hardware side and start building this chiplet. I did try a traditional ASIC design, which
is in my repo, but I might leave that for a later discussion because I found it very "samesy" with what I was seeing across the class and the literature
on the SW/HW co-design process. So I decided to change in a different direction. Instead, I thought back to the analog solution I had been exploring
early on and looking at what those could give me. I again found myself coming back. Specifically, after our class discussion on crossbars with
memristors and memcapacitors. So I wanted to explore that by starting with this prompt with ChatGPT.

"We've been talking a lot about NeRF, do you remember that? And our use of a resistive cross bar?"

![ChatGPT response to NeRF discussion](https://github.com/user-attachments/assets/d9bb0378-9ba5-4d4f-8718-45d9a21bbfc9)
![ChatGPT response to NeRF discussion 2](https://github.com/user-attachments/assets/58deeed4-9ff6-4d6e-9ccc-18cb667089df)

Okay so we see here that I have talked to the ChatGPT before about this! And lets dig deeper into that and the past questions I asked before here. This
prompt eventually leads me to the final solution seen in this project, but some other massively failed ones before this. I even at one point tried to
implement a traditional ASIC solution but after some more time in the class and reading the literature this felt as a very "samesy" solution as what I
am seeing. Instead, I want to return to the analog solution that I had discussed with ChatGPT in the early stages of this development. So let us go back
to that, let us look specifically at the architecture. And let us start with the HW-SW codesign that will allow us to create the boundary between the
hardware and software of the solution. But does it need that? Can it just be hardware? Should it be mixed signal? That is the first major question that
we see in the above discussion I had. Lets see the prompt that gets us there.

"I would like us to think where we could add hardware to this script? Where could we create the software/hardware boundary? I am thinking the MLP layer but there may be a better one. Let us use visualization in our discussion please to make this more clear if someone else read our conversation and was unaware of NeRF"

![HW-SW Codesign Architecture](https://github.com/user-attachments/assets/441b2113-e9dd-409c-b153-23d25a3f7754)

So we see here that we have an architectural diagram that shows a mixed signal solution. But clearly we led it here. I have asked specifically for it to
look at the MLP as the benchmarking and literature review I have done with ChatGPT. But that isn't enough. While the diagram is nice and does give us
some idea of where the LLM sees this going, I should make it explain its choices to us so I can do some analysis on what it is giving us. I do not
want to turn my brain off because for every bit I don't understand is another black box I myself am unable to verify the veracity of the solution.
So I ask it what it thinks about the above prompt question.

ChatGPT hones in on the fact that it wants to focus on parts that are highly parallelizable and stateless. While I agree with the first criteria the
latter seems to be a stretch I don't agree with (we do have FSMs after all). However, it leads to the following discussion points about why it chose
to move the parts it could into hardware.

For MLP: it particularly focuses on forward inference only which is fine. We don't plan to have for training so that is fine. Specifically it calls out
the fact that the MLP is stateless between queries since it is just a MAC operation between each process. It is computationally heavy and focuses on
high throughput that are needed that are all very easily moved to a hardware solution (reasonable considering we saw from our profiling that doing all
the matrix multiplication and data transfer takes us 10s of seconds in a system that takes roughly 30 seconds to run total). This seems reasonable to
me (but again I had also come to the same conclusion through the literature review, code review of the original paper, and the benchmarking I did with
my simple NeRF solution).

But why volume rendering? I don't plan to address that for this part of my paper as we can do that fairly easily in software and my simple NeRF algo is
entirely focused on the ray and accumulation performance of the process.

For Rendering: for this ChatGPT is really focused on the memory and hysteresis of the process. Which directly contradicts its stateless claims that it
gave above. Either way, this part isn't really worth dwelling on because it won't be addressed in this project. However, an analog solution with op-amps
could easily take advantage of DiffEq to solve this problem directly, with tunning. So we now understand why it wanted this in the above diagram. To
make it clear for the reader, moving forward I will be focusing on the MLP part of the diagram, the rest will be handwaved as a DSP that is our software
which we will assume to run as concurrently fast as we saw from our profiling (I am doing some handwaving here so we can focus on the analog solution I
plan to develop).

I find it always good to get some original analysis for some back of the envelop calculations. So lets get some for our hardware solution. Again I'm
trying to speed up our algorithm so some simple calculations on what we should or could expect are good, so lets ask.

"Let us  start with a benchmark to estimate the latency/speedup with MLP and rendering in hardware please"

![Software Benchmarking From the Paper](https://github.com/user-attachments/assets/edf99ea8-9e3c-4c74-be79-191d887aa106)
![GPU benchmark](https://github.com/user-attachments/assets/168d7475-cb8c-4b19-a086-de214ef4d1dc)
![ASIC benchmark](https://github.com/user-attachments/assets/ebd2947e-bace-42f8-a3a4-a3d9fd961474)
![Analog](https://github.com/user-attachments/assets/74bd8e21-4587-446d-ba6f-7aa606d207b0)

We already did benchmarking, so we know our performance is about inline with the GPU they give here, but that is okay because the analog solution I will
develop will do its own latency measurements. But we can see from the analog solution we are claiming ~50-100x speedup! I will keep that in my hat so I
can compare that to each other later on when actual simulation of the solution begins. So our rough draft estimate with the help of ChatGPT (or all of it
I should say) is that we will see us going from ~25ms for latency in software for the MLP to 250ns for the analog solution. That is quite the optimization that we would like to see!

![Theoretical Benchmark Speedup](https://github.com/user-attachments/assets/f89f533e-38d2-42cf-a3c8-89d71a55323f)

This led me down a very bad idea of creating an ASIC first because it would also give a 10x speedup! (Don't do this kids).

"Perfect, let us move on to designing the SystemVerilog interface for this MLP accelerator"

I don't want to spend to much time on this, since I didn't go this route for my design, but I think showing a few routes of this for how I got here will
be insightful and interesting to see how bad I feel ChatGPT is at Verilog. I won't spend to much time on this, but will dig in a bit.

ChatGPT begins by giving me the results we are going to lay out what it is going to accomplish. This is in the same chat from above where I was asking it
to help me build the architectural hardware-software boundary for the project. ChatGPT gives the following guidelines it will follow and gives me also
the outline of what the results should return.

![SV outline](https://github.com/user-attachments/assets/af200c75-5a14-4276-a377-27a3259ee69f)

```verilog
output [31:0] rgb_sigma [N] = mlp(pos_enc[N], dir_enc[N]);
```

It further explains what this SystemVerilog code is actually doing (which is nice, it seems to be understanding that I need detailed reasoning for
why it is doing something).

![Output goal](https://github.com/user-attachments/assets/e8ac665f-0d78-44f9-9d84-485c68cacc42)

A keen observer will notice that this doesn't actually line up. The `rgb_sigma` for example is 32-bt samples of N amount. So that works since each RGB
and opacity value can be clued in as an 8-bit unsigned integer. But, the encodings are just plain values of amount N of single bits. This is not the
64-bit values of N that ChatGPT thinks it is producing. Maybe we could address that later but I didn't notice it right away (I fell for the trap of
turning off my brain). The best part to me is that it gave me an actual stub. So before I'm even looking at code I can look at the outline that ChatGPT
wants to fill in with the code. This seems like a really good way to get understanding on the system (Yay ChatGPT!). However, what does this really
look like? Well, let us find out.

```verilog
module mlp_accelerator #(
    parameter integer IN_WIDTH = 32,         // Float width
    parameter integer POS_DIM   = 63,        // Encoded position
    parameter integer DIR_DIM   = 27,        // Encoded direction
    parameter integer OUT_DIM   = 4,         // RGB + sigma
    parameter integer SAMPLE_CNT = 65536     // Total points per frame
)(
    input  logic                   clk,
    input  logic                   rst_n,

    input  logic                   start,      // Trigger processing
    output logic                   ready,      // Ready to accept data
    output logic                   done,       // High when all output valid

    // Data input
    input  logic [IN_WIDTH-1:0]    pos_in [POS_DIM],
    input  logic [IN_WIDTH-1:0]    dir_in [DIR_DIM],
    input  logic                   in_valid,
    output logic                   in_ready,

    // Data output
    output logic [IN_WIDTH-1:0]    out_rgb_sigma [OUT_DIM],
    output logic                   out_valid,
    input  logic                   out_ready
);
```

Okay, so it is what it told me it would be, and look at that! The position encodings actually 63 bit values (why not 64 I don't know but that is a fairly
simple mistake I could fix. Remember, this didn't work and I decided quickly to move on from this). Okay, we have an outline of what will eventually
be a fruitless SystemVerilog module, but lets go a little further to show why I decided to move on to a different direction beyond just the code it is
creating.

"Let us flush out this SystemVerilog implementation for this stub"

Which provided some good code, but unfortunately the memory did not keep track of it through many cycles so we will need to walk through it here, I will
post a final product near the end of this as quickly as I can. This code had the common issue I am seeing with ChatGPT when it tries to use a hardware
description language, IMPLIED LATCHES! We don't want that! So I ask ChatGPT to fix that for me.

"we have some implicit latches in the last 4 always_ff blocks. Make sure we have an else or default condition for assignments before the if blocks"

And it did that, it could probably used a better technique where things are assigned first in the loop before the case statements but it replaces the if
blocks with corresponding else blocks. However, I noticed it was doing fully assignment via `for` loops in the code. I don't want that, since the
dimension of the layers matches we should just be able to assign directly at values change just for that array selection. So why are we wasting time with
these for loops? I request it to fix this.

"Again you've added the implicit latches again. What if you just assign the variable to itself in the else blocks for the last four alwasy_ff? Don't use a for loop"

This does give me the results I'm looking for. So implicit latches are removed and this would actually be synthesizable! But becoming a circuit does
not mean a working circuit, and I would be a bad engineer if I just accepted what the machine gave me, plus it asks if I want enhancements and we do
in fact want that! So I ask ChatGPT to give me enhancements to the current project and it does produce them for me! I start by having it stub out the
MLP function to an actual MAC layer. So a MAC module is added to the code giving the capability to run the MAC logic (the thing that really needs
enhanced in our MLP). Because we are doing this in hardware, we want to keep the activation function simple so I request for an ReLU which is created
with another simple SV function that can be called in the code. So now the stubs that were function calls but not truly synthesizable are removed, I
request the second and final projection layers of our MLP are designed. As we saw before we usually have 4 layers to this, but the original SV
solution provided by ChatGPT only had 2, we obviously want to get the middle 2 hidden layers in as well. Now I have the system but one thing is bothering
me, how do the weights and biases get programmed into our system?

"because these all happen at the compute stage, how do we handle that issue? Where are our weights and biases for all three layers coming from? Since we load all positions at once is that a problem?"

ChatGPT suggest this could be fixed overtime (not an acceptable solution in my opinion) or we can load and enable these values so that we can essentially
tell the system when to start. Pretty simple idea, load enabled registers aren't breaking ground here and about the solution I would expect from ChatGPT, 
and honestly one I would have come up with myself. So I have it generate this for me... and the damn latches are back. A couple prompts later (the larger
the file gets, the less skilled ChatGPT is at handling it) and I have a solution I find acceptable. Then I have it expand the loader to all the weights
throughout the system (this should be a BRAM solution or the like but it looks fairly similar in the design) and I'm happy with that. Ultimately I end up with something that looks like this:

```verilog
module mlp_accelerator #(
    parameter integer IN_WIDTH   = 32,         // Float width
    parameter integer POS_DIM    = 63,         // Encoded position dims
    parameter integer DIR_DIM    = 27,         // Encoded direction dims
    parameter integer OUT_DIM    = 4,          // RGB + sigma
    parameter integer SAMPLE_CNT = 65536,      // Total number of samples
    parameter integer L1_UNITS   = 256,        // Neurons in first MLP layer
    parameter integer L2_UNITS   = 256         // Neurons in second MLP layer
)(
    input  logic                  clk,
    input  logic                  rst_n,

    input  logic                  start,
    output logic                  ready,
    output logic                  done,

    input  logic                  load_mode,         // Set high to load weights
    input  logic [15:0]           load_addr,         // Address for loading weights
    input  logic [IN_WIDTH-1:0]   load_data,         // Data for loading
    input  logic                  load_valid,        // Valid signal for loading

    input  logic [IN_WIDTH-1:0]   pos_in [POS_DIM],
    input  logic [IN_WIDTH-1:0]   dir_in [DIR_DIM],
    input  logic                  in_valid,
    output logic                  in_ready,

    output logic [IN_WIDTH-1:0]   out_rgb_sigma [OUT_DIM],
    output logic                  out_valid,
    input  logic                  out_ready
);

  typedef enum logic [2:0] {
    IDLE, READ, COMPUTE_L1, COMPUTE_L2, COMPUTE_PROJ, WRITE, DONE
  } state_t;

  state_t state, next_state;
  logic [$clog2(SAMPLE_CNT)-1:0] sample_idx;

  logic [IN_WIDTH-1:0] pos_reg [POS_DIM];
  logic [IN_WIDTH-1:0] dir_reg [DIR_DIM];
  logic [IN_WIDTH-1:0] out_reg [OUT_DIM];

  logic signed [IN_WIDTH-1:0] layer1_out [L1_UNITS];
  logic signed [IN_WIDTH-1:0] layer1_weights [L1_UNITS][POS_DIM];
  logic signed [IN_WIDTH-1:0] layer1_bias [L1_UNITS];

  logic signed [IN_WIDTH-1:0] layer2_out [L2_UNITS];
  logic signed [IN_WIDTH-1:0] layer2_weights [L2_UNITS][L1_UNITS];
  logic signed [IN_WIDTH-1:0] layer2_bias [L2_UNITS];

  logic signed [IN_WIDTH-1:0] proj_weights [OUT_DIM][L2_UNITS + DIR_DIM];
  logic signed [IN_WIDTH-1:0] proj_bias [OUT_DIM];

  function logic signed [IN_WIDTH-1:0] relu(input logic signed [IN_WIDTH-1:0] x);
    return (x < 0) ? 0 : x;
  endfunction

  function logic signed [IN_WIDTH-1:0] sigmoid(input logic signed [IN_WIDTH-1:0] x);
    return x / (1 + ((x < 0) ? -x : x)); // Approximation
  endfunction

  function logic signed [IN_WIDTH-1:0] softplus(input logic signed [IN_WIDTH-1:0] x);
    return (x < 0) ? 0 : x; // Approximation
  endfunction

  always_ff @(posedge clk or negedge rst_n) begin
    if (!rst_n)
      state <= IDLE;
    else
      state <= next_state;
  end

  always_comb begin
    next_state = state;
    case (state)
      IDLE: if (start) next_state = READ;
      READ: if (in_valid) next_state = COMPUTE_L1;
      COMPUTE_L1: next_state = COMPUTE_L2;
      COMPUTE_L2: next_state = COMPUTE_PROJ;
      COMPUTE_PROJ: next_state = WRITE;
      WRITE: next_state = (sample_idx == SAMPLE_CNT-1) ? DONE : READ;
      DONE: next_state = IDLE;
    endcase
  end

  assign in_ready = (state == READ);
  assign out_valid = (state == WRITE);
  assign ready = (state == IDLE);
  assign done = (state == DONE);

  always_ff @(posedge clk) begin
    if (state == READ && in_valid) begin
      pos_reg <= pos_in;
      dir_reg <= dir_in;
    end else begin
      pos_reg <= pos_reg;
      dir_reg <= dir_reg;
    end
  end

  always_ff @(posedge clk) begin
    if (state == COMPUTE_L1) begin
      for (int u = 0; u < L1_UNITS; u++) begin
        logic signed [IN_WIDTH-1:0] acc = layer1_bias[u];
        for (int i = 0; i < POS_DIM; i++) begin
          acc += (layer1_weights[u][i] * pos_reg[i]);
        end
        layer1_out[u] <= relu(acc);
      end
    end else begin
      layer1_out <= layer1_out;
    end
  end

  always_ff @(posedge clk) begin
    if (state == COMPUTE_L2) begin
      for (int u = 0; u < L2_UNITS; u++) begin
        logic signed [IN_WIDTH-1:0] acc = layer2_bias[u];
        for (int i = 0; i < L1_UNITS; i++) begin
          acc += (layer2_weights[u][i] * layer1_out[i]);
        end
        layer2_out[u] <= relu(acc);
      end
    end else begin
      layer2_out <= layer2_out;
    end
  end

  always_ff @(posedge clk) begin
    if (state == COMPUTE_PROJ) begin
      for (int o = 0; o < OUT_DIM; o++) begin
        logic signed [IN_WIDTH-1:0] acc = proj_bias[o];
        for (int i = 0; i < L2_UNITS; i++) acc += proj_weights[o][i] * layer2_out[i];
        for (int j = 0; j < DIR_DIM; j++) acc += proj_weights[o][L2_UNITS + j] * dir_reg[j];

        if (o < 3)
          out_reg[o] <= sigmoid(acc); // RGB
        else
          out_reg[o] <= softplus(acc); // Sigma
      end
    end else begin
      out_reg <= out_reg;
    end
  end

  always_ff @(posedge clk) begin
    if (state == WRITE && out_ready) begin
      out_rgb_sigma <= out_reg;
    end else begin
      out_rgb_sigma <= out_rgb_sigma;
    end
  end

  always_ff @(posedge clk or negedge rst_n) begin
    if (!rst_n) sample_idx <= 0;
    else if (state == WRITE && out_ready) sample_idx <= sample_idx + 1;
    else if (state == IDLE) sample_idx <= 0;
    else sample_idx <= sample_idx;
  end

  always_ff @(posedge clk) begin
    if (load_mode && load_valid) begin
      case (load_addr[15:12])
        4'h0: layer1_weights[load_addr[11:8]][load_addr[7:0]] <= load_data;
        4'h1: layer1_bias[load_addr[7:0]] <= load_data;
        4'h2: layer2_weights[load_addr[11:8]][load_addr[7:0]] <= load_data;
        4'h3: layer2_bias[load_addr[7:0]] <= load_data;
        4'h4: proj_weights[load_addr[11:8]][load_addr[7:0]] <= load_data;
        4'h5: proj_bias[load_addr[7:0]] <= load_data;
        default: ;
      endcase
    end else begin
      // No weight update
    end
  end

endmodule
```

And this kind of testbench

```verilog
// SystemVerilog fixes for mlp_accelerator static initialization errors

  always_ff @(posedge clk) begin
    if (state == COMPUTE_L1) begin
      for (int u = 0; u < L1_UNITS; u++) begin
        automatic logic signed [IN_WIDTH-1:0] acc;
        acc = layer1_bias[u];
        for (int i = 0; i < POS_DIM; i++) begin
          acc += (layer1_weights[u][i] * pos_reg[i]);
        end
        layer1_out[u] <= relu(acc);
      end
    end else begin
      layer1_out <= layer1_out;
    end
  end

  always_ff @(posedge clk) begin
    if (state == COMPUTE_L2) begin
      for (int u = 0; u < L2_UNITS; u++) begin
        automatic logic signed [IN_WIDTH-1:0] acc;
        acc = layer2_bias[u];
        for (int i = 0; i < L1_UNITS; i++) begin
          acc += (layer2_weights[u][i] * layer1_out[i]);
        end
        layer2_out[u] <= relu(acc);
      end
    end else begin
      layer2_out <= layer2_out;
    end
  end

  always_ff @(posedge clk) begin
    if (state == COMPUTE_PROJ) begin
      for (int o = 0; o < OUT_DIM; o++) begin
        automatic logic signed [IN_WIDTH-1:0] acc;
        acc = proj_bias[o];
        for (int i = 0; i < L2_UNITS; i++) acc += proj_weights[o][i] * layer2_out[i];
        for (int j = 0; j < DIR_DIM; j++) acc += proj_weights[o][L2_UNITS + j] * dir_reg[j];

        if (o < 3)
          out_reg[o] <= sigmoid(acc); // RGB
        else
          out_reg[o] <= softplus(acc); // Sigma
      end
    end else begin
      out_reg <= out_reg;
    end
  end
```

As mentioned above, I decided to switch from this direction. Why? Well the testbench didn't work, I noticed major flaws in the design process that I had
missed (again I turned my brain off), and this seemed very similar to what modern approaches are. I took this class to stretch myself and this felt like
I was taking the easy way out. I also, out of all honesty, felt like ChatGPT just wasn't good for this kind of solution. For a toy version possibly, but
for something like NeRF I felt this wasbeyond its capabilities and mine to really bring it home. But I do have a fairly strong understanding of the
analog world, and I wanted to try that out. What would that look like? What would that be comparable too. So I decided to go in that direction instead!

So this returns me to the original prompt I had shown at the beginning here, it was time to recalibrate and try something different! I was glad I tried
the failed ASIC route because it revitalized me in my ability to assess the machine and see its limitation, but it was time to really hoof it and try to
get an analog solution up and running!

"Wonderful! We will talk about simulating the cross bar here soon, however, we will need DACs and ADCs  to feed to our DSP, I believe you agree. It would be good if we could have at least 1kb of precision (128 Bytes precision). But we need a way to simulate the delay for that as well. How can we do this?"

I needed to know what I was looking for here. I had an idea of the crossbar solution and what that could look like, but what about this possible solution
space for the DACs and ADCs. Remembering that ChatGPT gave me some analysis, I thought it would be good to dive deeper. Not all ADC/DACs are made equal
so I wanted to see what my limitations and possibilities were if I went down this route. ChatGPT gave me the below handy table and it also discussed that I could do my own simulation or use something called NeuroSim that is profiled for this specific kind of problem. That is interesting, so I wanted to
explore that solution space first.

![ADC/DAC basic measurements](https://github.com/user-attachments/assets/72453a8b-1ba6-448f-b8b3-affb62805eab)

To make a long story short, NeuroSim for crossbar and ADC/DAC measurements was a complete failure for me. I forked the project thinking I would need to
make it into a submodule to be used with my project. I tried following some of ChatGPTs suggested but they were just plain wrong. It clearly had no idea
how the project worked, like at all. It hallucinated everything it gave me. File names, file structures, file operations. I used it to help me solve some
small problems but my gosh was it bad at it. Nothing was working and there was a python portion that I didn't need and that ChatGPT didn't even know it
existed. I got tired of feeding files into it, and decided to move on. I would take the other idea and come up with my own simulations!

"Yes lets start with a python simulation model, please break down exactly what each thing is doing in detail (at a minimum 3 paragraphs per point) with realistic delays and system analysis."

Wonderful, it seems that ChatGPT is actually beginning to get what I am asking from it and is giving me logical analysis with easily cross referenced
values so that I can validate what it is doing. I like this. For example after this prompt this is what ChatGPT provided me with so that I can see how
it is going to do its DAC analysis.

![DAC Result output](https://github.com/user-attachments/assets/9a7666c0-7e29-420c-9180-543a1c0919a7)
![DAC timing](https://github.com/user-attachments/assets/4a709aaa-0727-4aaf-aaa9-29a5b8c0d9fb)

This is great! Now we are cooking with smoke! (This took far too many days than I care to admit to). So we can see everything ChatGPT was producing for
me below. We see that we are looking at about 30 ns worst case scenario through the ADC and DAC interfaces to the crossbar and roughly 2ns per crossbar
element in a 128x256 (I will have much more than that but I can extrapolate a single cross bar based on our measurements and best case guesses from 
what I have seen in the estimations). Below is an extensive capture of those measurements but now I have an idea of how we are going to build up these
python scripts to do my calculations.

![Xbar function](https://github.com/user-attachments/assets/76217da1-2a97-4639-ae8f-0ff17311a851)
![Realistic xbar delays](https://github.com/user-attachments/assets/8de1aec3-526b-4f80-82df-f5e07c67c678)
![ADC tradeoffs](https://github.com/user-attachments/assets/91d6b221-2f37-40bd-9f35-490c37a10852)
![ADC delay](https://github.com/user-attachments/assets/29bf9630-502d-4bfe-b5bd-ad0448202af1)
![Simulation](https://github.com/user-attachments/assets/38370766-2e07-4794-a8bb-8ff63faf9c98)

Wonderful, this is what I want so let me tell ChatGPT that this is what I want.

"Lets create a script file and lets make it handle batching"

```python
import numpy as np
import pandas as pd

# System constants for realistic modeling (in nanoseconds and picojoules)
DAC_LATENCY_PER_BIT_NS = 0.4
DAC_ENERGY_PER_BIT_PJ = 0.01

ADC_LATENCY_PER_BIT_NS = 1.0
ADC_ENERGY_PER_BIT_PJ = 0.05

CROSSBAR_LATENCY_NS = 2.0
CONDUCTANCE_ON = 1 / 24e3
CONDUCTANCE_OFF = 1 / (24e3 * 100)
CROSSBAR_VOLTAGE = 0.5
CROSSBAR_PULSE_WIDTH_NS = 2.0

def simulate_crossbar_mlp(input_batch, weight_matrices, dac_bits=10, adc_bits=10):
    batch_size = input_batch.shape[0]
    total_latency = 0
    total_energy = 0
    activations = input_batch
    layer_breakdown = []

    for idx, weights in enumerate(weight_matrices):
        N, M = weights.shape

        dac_latency = dac_bits * DAC_LATENCY_PER_BIT_NS
        dac_energy = batch_size * N * dac_bits * DAC_ENERGY_PER_BIT_PJ

        crossbar_latency = CROSSBAR_LATENCY_NS
        avg_conductance = (CONDUCTANCE_ON + CONDUCTANCE_OFF) / 2
        crossbar_energy = (batch_size * N * M *
                           (CROSSBAR_VOLTAGE ** 2) *
                           avg_conductance *
                           (CROSSBAR_PULSE_WIDTH_NS * 1e-9)) * 1e12

        adc_latency = adc_bits * ADC_LATENCY_PER_BIT_NS
        adc_energy = batch_size * M * adc_bits * ADC_ENERGY_PER_BIT_PJ

        layer_latency = dac_latency + crossbar_latency + adc_latency
        layer_energy = dac_energy + crossbar_energy + adc_energy

        total_latency += layer_latency
        total_energy += layer_energy

        activations = np.dot(activations, weights)

        layer_breakdown.append({
            'layer': idx + 1,
            'input_dim': N,
            'output_dim': M,
            'batch_size': batch_size,
            'dac_latency_ns': dac_latency,
            'crossbar_latency_ns': crossbar_latency,
            'adc_latency_ns': adc_latency,
            'total_latency_ns': layer_latency,
            'dac_energy_pj': dac_energy,
            'crossbar_energy_pj': crossbar_energy,
            'adc_energy_pj': adc_energy,
            'total_energy_pj': layer_energy
        })

    return total_latency, total_energy, layer_breakdown

def main():
    np.random.seed(0)
    input_dim = 84
    batch_size = 8
    input_batch = np.random.rand(batch_size, input_dim)

    weight_matrices = [
        np.random.rand(84, 256),
        np.random.rand(256, 256),
        np.random.rand(256, 4)
    ]

    total_latency, total_energy, breakdown = simulate_crossbar_mlp(input_batch, weight_matrices)
    df = pd.DataFrame(breakdown)
    print(df.to_string(index=False))
    print(f"\nTotal Latency: {total_latency:.2f} ns")
    print(f"Total Energy: {total_energy:.2f} pJ")

if __name__ == "__main__":
    main()
```

Wonderful! And this produces a nice complex table.

![Crossbar table simulation](https://github.com/user-attachments/assets/d651fa02-ac97-4894-bc2a-5c92b12b8fe9)

This is good, but I'm a visual learner, so I would like to get some visualization here.

"I would like to add visualization and for this to run batches if possible."

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Constants for realistic analog hardware
DAC_LATENCY_PER_BIT_NS = 0.4
DAC_ENERGY_PER_BIT_PJ = 0.01
ADC_LATENCY_PER_BIT_NS = 1.0
ADC_ENERGY_PER_BIT_PJ = 0.05
CROSSBAR_LATENCY_NS = 2.0
CONDUCTANCE_ON = 1 / 24e3
CONDUCTANCE_OFF = 1 / (24e3 * 100)
CROSSBAR_VOLTAGE = 0.5
CROSSBAR_PULSE_WIDTH_NS = 2.0

def simulate_crossbar_mlp(input_batch, weight_matrices, dac_bits=10, adc_bits=10):
    batch_size = input_batch.shape[0]
    total_latency = 0
    total_energy = 0
    activations = input_batch
    layer_breakdown = []

    for idx, weights in enumerate(weight_matrices):
        N, M = weights.shape
        dac_latency = dac_bits * DAC_LATENCY_PER_BIT_NS
        dac_energy = batch_size * N * dac_bits * DAC_ENERGY_PER_BIT_PJ
        crossbar_latency = CROSSBAR_LATENCY_NS
        avg_conductance = (CONDUCTANCE_ON + CONDUCTANCE_OFF) / 2
        crossbar_energy = (batch_size * N * M * (CROSSBAR_VOLTAGE ** 2) * avg_conductance * (CROSSBAR_PULSE_WIDTH_NS * 1e-9)) * 1e12
        adc_latency = adc_bits * ADC_LATENCY_PER_BIT_NS
        adc_energy = batch_size * M * adc_bits * ADC_ENERGY_PER_BIT_PJ

        layer_latency = dac_latency + crossbar_latency + adc_latency
        layer_energy = dac_energy + crossbar_energy + adc_energy

        total_latency += layer_latency
        total_energy += layer_energy

        activations = np.dot(activations, weights)

        layer_breakdown.append({
            'Layer': f'Layer {idx + 1}',
            'DAC Latency (ns)': dac_latency,
            'Crossbar Latency (ns)': crossbar_latency,
            'ADC Latency (ns)': adc_latency,
            'Total Latency (ns)': layer_latency,
            'DAC Energy (pJ)': dac_energy,
            'Crossbar Energy (pJ)': crossbar_energy,
            'ADC Energy (pJ)': adc_energy,
            'Total Energy (pJ)': layer_energy
        })

    return total_latency, total_energy, pd.DataFrame(layer_breakdown)

def visualize_breakdown(df, prefix="batch_8"):
    df.set_index('Layer', inplace=True)
    latency_df = df[['DAC Latency (ns)', 'Crossbar Latency (ns)', 'ADC Latency (ns)']]
    energy_df = df[['DAC Energy (pJ)', 'Crossbar Energy (pJ)', 'ADC Energy (pJ)']]

    latency_df.plot(kind='bar', stacked=True, title='Latency Breakdown per Layer')
    plt.ylabel('Latency (ns)')
    plt.tight_layout()
    plt.savefig(f"{prefix}_latency.png")
    plt.close()

    energy_df.plot(kind='bar', stacked=True, title='Energy Breakdown per Layer')
    plt.ylabel('Energy (pJ)')
    plt.tight_layout()
    plt.savefig(f"{prefix}_energy.png")
    plt.close()

def main():
    np.random.seed(0)
    input_dim = 84
    batch_sizes = [128, 512, 1024, 2048]
    all_results = []

    for batch_size in batch_sizes:
        input_batch = np.random.rand(batch_size, input_dim)
        weight_matrices = [
            np.random.rand(84, 256),
            np.random.rand(256, 256),
            np.random.rand(256, 4)
        ]

        total_latency, total_energy, breakdown_df = simulate_crossbar_mlp(input_batch, weight_matrices)
        all_results.append({
            'Batch Size': batch_size,
            'Total Latency (ns)': total_latency,
            'Total Energy (pJ)': total_energy
        })

        print(f"\n=== Batch Size: {batch_size} ===")
        print(breakdown_df.to_string(index=False))

        if batch_size == 1024:
            visualize_breakdown(breakdown_df, prefix="batch_8")

    summary_df = pd.DataFrame(all_results)
    print("\n=== Summary Across Batch Sizes ===")
    print(summary_df.to_string(index=False))

    summary_df.plot(x='Batch Size', y='Total Latency (ns)', marker='o')
    plt.title('Latency vs Batch Size')
    plt.grid(True)
    plt.tight_layout()
    plt.savefig("batch_scaling_summary.png")
    plt.close()

if __name__ == "__main__":
    main()
```

Which produced the following graphs

![graph 1](https://github.com/sweeksBigBlue/AI_Hardware/blob/feat/doc/proj/hw/output%20(1).png)
![graph 2](https://github.com/sweeksBigBlue/AI_Hardware/blob/feat/doc/proj/hw/output%20(2).png)
![graph 3](https://github.com/sweeksBigBlue/AI_Hardware/blob/feat/doc/proj/hw/output.png)

Okay, so these give me some ideas of energy and timing representation of these systems against typical batch runs. But this might be more than I really
need because how will I compare this to a SPICE run? Really, I'm looking for latency here. I want to speed things up, make it better. So how am I going
to do this with these graphs? Feels a bit too noisy. So I decide to fix that.

"I only care about latency for the batch_scaling_summary.png, can you add that please? Keep the .png names the same please."

I do not have the old latency + energy measurements but I did get the correct values more representative of what I was looking for which were provided
here below.

![batchE](https://github.com/sweeksBigBlue/AI_Hardware/blob/feat/doc/proj/hw/batch_8_energy.png)
![batchL](https://github.com/sweeksBigBlue/AI_Hardware/blob/feat/doc/proj/hw/batch_8_latency.png)

Okay, I did get the results I was looking for. That is good! But I asked for batches for my python simulation, but I didn't really take the time to
understand what batches are here (or worse I may have made the wrong assumption it was different runs with different parameters)! So I should clarify
that before moving forward so I'm not just stuck doing the wrong thing without even knowing it. So lets ask the LLM what it is actually doing with the
batches rather than me guessing at it.

"What are the batch sizes representing?"

I'm not sure I can summarize ChatGPT better and not sure I should, so instead I will present below in full what its response was.

![Analog Batch](https://github.com/user-attachments/assets/23e37a17-8597-4d16-8750-ffbae08508aa)
![Analog Batch 2](https://github.com/user-attachments/assets/883bbc95-6972-421e-84b8-d9556c3cfd61)

Okay so it is supposed to represent Rays that are coming into the system. [1, 8, 16, 32, 64] are not a good representation of the amount of arrays we
should be expecting to process in our simple NeRF. We are probably going to be processing at least a couple of Ki of ray data per inference forward
pass. So I should make that more representative so lets get that.

"Can we make the batch sizes in our simulator code representative of what we expect to see from our NeRF scripts have shown?"

This is good for the LLM to help me flush this out and it definitely comes back with the correct expectations of what I wanted. It is now going to do
batches of [128, 256, 512, 1024, 2048]. So that should be more reasonable for an edge device. It could go up to 4Ki of rays but I do want to be power
aware and I won't really have a good way of analyzing that, so I must keep that in mind and make educated guesses on what can be done. So 2Ki seems fine
for the stated goal of this project. This gives me the following outline of code.

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Constants for realistic analog hardware
DAC_LATENCY_PER_BIT_NS = 0.4
DAC_ENERGY_PER_BIT_PJ = 0.01
ADC_LATENCY_PER_BIT_NS = 1.0
ADC_ENERGY_PER_BIT_PJ = 0.05
CROSSBAR_LATENCY_NS = 2.0
CONDUCTANCE_ON = 1 / 24e3
CONDUCTANCE_OFF = 1 / (24e3 * 100)
CROSSBAR_VOLTAGE = 0.5
CROSSBAR_PULSE_WIDTH_NS = 2.0

def simulate_crossbar_mlp(input_batch, weight_matrices, dac_bits=10, adc_bits=10):
    batch_size = input_batch.shape[0]
    total_latency = 0
    total_energy = 0
    activations = input_batch
    layer_breakdown = []

    for idx, weights in enumerate(weight_matrices):
        N, M = weights.shape
        dac_latency = dac_bits * DAC_LATENCY_PER_BIT_NS
        dac_energy = batch_size * N * dac_bits * DAC_ENERGY_PER_BIT_PJ
        crossbar_latency = CROSSBAR_LATENCY_NS
        avg_conductance = (CONDUCTANCE_ON + CONDUCTANCE_OFF) / 2
        crossbar_energy = (batch_size * N * M * (CROSSBAR_VOLTAGE ** 2) * avg_conductance * (CROSSBAR_PULSE_WIDTH_NS * 1e-9)) * 1e12
        adc_latency = adc_bits * ADC_LATENCY_PER_BIT_NS
        adc_energy = batch_size * M * adc_bits * ADC_ENERGY_PER_BIT_PJ

        layer_latency = dac_latency + crossbar_latency + adc_latency
        layer_energy = dac_energy + crossbar_energy + adc_energy

        total_latency += layer_latency
        total_energy += layer_energy

        activations = np.dot(activations, weights)

        layer_breakdown.append({
            'Layer': f'Layer {idx + 1}',
            'DAC Latency (ns)': dac_latency,
            'Crossbar Latency (ns)': crossbar_latency,
            'ADC Latency (ns)': adc_latency,
            'Total Latency (ns)': layer_latency,
            'DAC Energy (pJ)': dac_energy,
            'Crossbar Energy (pJ)': crossbar_energy,
            'ADC Energy (pJ)': adc_energy,
            'Total Energy (pJ)': layer_energy
        })

    return total_latency, total_energy, pd.DataFrame(layer_breakdown)

def visualize_breakdown(df, prefix="batch_8"):
    df.set_index('Layer', inplace=True)
    latency_df = df[['DAC Latency (ns)', 'Crossbar Latency (ns)', 'ADC Latency (ns)']]
    energy_df = df[['DAC Energy (pJ)', 'Crossbar Energy (pJ)', 'ADC Energy (pJ)']]

    latency_df.plot(kind='bar', stacked=True, title='Latency Breakdown per Layer')
    plt.ylabel('Latency (ns)')
    plt.tight_layout()
    plt.savefig(f"{prefix}_latency.png")
    plt.close()

    energy_df.plot(kind='bar', stacked=True, title='Energy Breakdown per Layer')
    plt.ylabel('Energy (pJ)')
    plt.tight_layout()
    plt.savefig(f"{prefix}_energy.png")
    plt.close()

def main():
    np.random.seed(0)
    input_dim = 84
    batch_sizes = [128, 512, 1024, 2048]
    all_results = []

    for batch_size in batch_sizes:
        input_batch = np.random.rand(batch_size, input_dim)
        weight_matrices = [
            np.random.rand(84, 256),
            np.random.rand(256, 256),
            np.random.rand(256, 4)
        ]

        total_latency, total_energy, breakdown_df = simulate_crossbar_mlp(input_batch, weight_matrices)
        all_results.append({
            'Batch Size': batch_size,
            'Total Latency (ns)': total_latency,
            'Total Energy (pJ)': total_energy
        })

        print(f"\n=== Batch Size: {batch_size} ===")
        print(breakdown_df.to_string(index=False))

        if batch_size == 1024:
            visualize_breakdown(breakdown_df, prefix="batch_8")

    summary_df = pd.DataFrame(all_results)
    print("\n=== Summary Across Batch Sizes ===")
    print(summary_df.to_string(index=False))

    summary_df.plot(x='Batch Size', y='Total Latency (ns)', marker='o')
    plt.title('Latency vs Batch Size')
    plt.grid(True)
    plt.tight_layout()
    plt.savefig("batch_scaling_summary.png")
    plt.close()

if __name__ == "__main__":
    main()
```

And now I can get the following data out for my simulation

![accurate batching](https://github.com/sweeksBigBlue/AI_Hardware/blob/feat/doc/proj/hw/batch_scaling_summary.png)

Wonderful! This is what I wanted! Now we have some elements and measurements for the crossbar system (DAC--> Xbar --> ADC) so lets start doing some
pinpoint measuring on the ADC/DACs. It SHOULDN'T affect latency and throughput for our system, but I don't want to leave anything to chance.

"Awesome! Okay, lets adjust our script (or create a new one) to sweep ADC/DAC bits to see our latency improvements and other changes that might be useful for our analog chip."

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Constants for realistic analog hardware
DAC_LATENCY_PER_BIT_NS = 0.4
DAC_ENERGY_PER_BIT_PJ = 0.01
ADC_LATENCY_PER_BIT_NS = 1.0
ADC_ENERGY_PER_BIT_PJ = 0.05
CROSSBAR_LATENCY_NS = 2.0
CONDUCTANCE_ON = 1 / 24e3
CONDUCTANCE_OFF = 1 / (24e3 * 100)
CROSSBAR_VOLTAGE = 0.5
CROSSBAR_PULSE_WIDTH_NS = 2.0

batch_size = 1024
input_dim = 84

weight_matrices = [
    np.random.rand(84, 256),
    np.random.rand(256, 256),
    np.random.rand(256, 4)
]

def nonlinear_dac_latency(bits):
    return DAC_LATENCY_PER_BIT_NS * bits ** 1.05

def nonlinear_adc_latency(bits):
    if bits <= 6:
        return ADC_LATENCY_PER_BIT_NS * bits
    else:
        return 6 * ADC_LATENCY_PER_BIT_NS + ((bits - 6) ** 1.5)

def simulate(dac_bits, adc_bits):
    input_batch = np.random.rand(batch_size, input_dim)
    total_latency = 0
    total_energy = 0
    activations = input_batch

    for weights in weight_matrices:
        N, M = weights.shape
        dac_latency = nonlinear_dac_latency(dac_bits)
        dac_energy = batch_size * N * dac_bits * DAC_ENERGY_PER_BIT_PJ
        crossbar_latency = CROSSBAR_LATENCY_NS
        avg_conductance = (CONDUCTANCE_ON + CONDUCTANCE_OFF) / 2
        crossbar_energy = (batch_size * N * M * (CROSSBAR_VOLTAGE ** 2) * avg_conductance * (CROSSBAR_PULSE_WIDTH_NS * 1e-9)) * 1e12
        adc_latency = nonlinear_adc_latency(adc_bits)
        adc_energy = batch_size * M * adc_bits * ADC_ENERGY_PER_BIT_PJ

        total_latency += dac_latency + crossbar_latency + adc_latency
        total_energy += dac_energy + crossbar_energy + adc_energy

        activations = np.dot(activations, weights)

    return total_latency, total_energy

def main():
    sweep_bits = range(2, 13)
    results = []

    for bits in sweep_bits:
        latency, energy = simulate(dac_bits=bits, adc_bits=bits)
        results.append({
            'Resolution (bits)': bits,
            'Total Latency (ns)': latency,
            'Total Energy (pJ)': energy
        })

    df = pd.DataFrame(results)
    print(df.to_string(index=False))

    df.plot(x='Resolution (bits)', y='Total Latency (ns)', marker='o', title='Latency vs DAC/ADC Resolution')
    plt.grid(True)
    plt.tight_layout()
    plt.savefig("latency_vs_bits.png")
    plt.close()

    df.plot(x='Resolution (bits)', y='Total Energy (pJ)', marker='o', title='Energy vs DAC/ADC Resolution')
    plt.grid(True)
    plt.tight_layout()
    plt.savefig("energy_vs_bits.png")
    plt.close()

if __name__ == "__main__":
    main()
```

At first glance this looks fine, but there is a problem:
![Linear sweep](https://github.com/user-attachments/assets/e02c7fe2-7668-4f18-bd6a-82a7d89ee509)

That is linear! Remember I had it give me the equations beforehand above on how we would be mathematically representing these analysis. The math
specifically shows a non-linear pattern. So We should see a non-linear growth here and we don't. So this graph and the associated python code with it
can't be considered usable. We need something real, something I can actually see real measurements from that we can compare. So I need to double check
with ChatGPT on why I got a linear plot for a non-linear problem.

"This looks linear, I thought we should see non-linear growth?"

And sure enough, ChatGPT agrees. It clearly went with the path of least resistance to come up with this graph (not a big deal) but it recognizes the problem.

![Why it isn't linear](https://github.com/user-attachments/assets/da874261-8d1f-4bb9-875d-d985ee9738a7)

Perfect, it even suggest code fixes.

```python
dac_latency = 0.4 * dac_bits ** 1.1
adc_latency = 1.0 * adc_bits ** 1.2

if adc_bits <= 6:
    adc_latency = adc_bits * 1.0
else:
    adc_latency = 6 + (adc_bits - 6) ** 1.5  # saturation + overhead
```

So we can see non-linear growth and saturation with ADC of bits value greater than 6 as expected (we would implement this 10 or 12 bits deep after all).
So now I want this for the actual simulation so I request ChatGPT to make these changes.

"Yes, we want to be as realistic as possible and add non-linear latency models to our simulator"

And it gives the following results:

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Constants for realistic analog hardware
DAC_LATENCY_PER_BIT_NS = 0.4
DAC_ENERGY_PER_BIT_PJ = 0.01
ADC_LATENCY_PER_BIT_NS = 1.0
ADC_ENERGY_PER_BIT_PJ = 0.05
CROSSBAR_LATENCY_NS = 2.0
CONDUCTANCE_ON = 1 / 24e3
CONDUCTANCE_OFF = 1 / (24e3 * 100)
CROSSBAR_VOLTAGE = 0.5
CROSSBAR_PULSE_WIDTH_NS = 2.0

batch_size = 1024
input_dim = 84

weight_matrices = [
    np.random.rand(84, 256),
    np.random.rand(256, 256),
    np.random.rand(256, 4)
]

def nonlinear_dac_latency(bits):
    return DAC_LATENCY_PER_BIT_NS * bits ** 1.05

def nonlinear_adc_latency(bits):
    if bits <= 6:
        return ADC_LATENCY_PER_BIT_NS * bits
    else:
        return 6 * ADC_LATENCY_PER_BIT_NS + ((bits - 6) ** 1.5)

def simulate(dac_bits, adc_bits):
    input_batch = np.random.rand(batch_size, input_dim)
    total_latency = 0
    total_energy = 0
    activations = input_batch

    for weights in weight_matrices:
        N, M = weights.shape
        dac_latency = nonlinear_dac_latency(dac_bits)
        dac_energy = batch_size * N * dac_bits * DAC_ENERGY_PER_BIT_PJ
        crossbar_latency = CROSSBAR_LATENCY_NS
        avg_conductance = (CONDUCTANCE_ON + CONDUCTANCE_OFF) / 2
        crossbar_energy = (batch_size * N * M * (CROSSBAR_VOLTAGE ** 2) * avg_conductance * (CROSSBAR_PULSE_WIDTH_NS * 1e-9)) * 1e12
        adc_latency = nonlinear_adc_latency(adc_bits)
        adc_energy = batch_size * M * adc_bits * ADC_ENERGY_PER_BIT_PJ

        total_latency += dac_latency + crossbar_latency + adc_latency
        total_energy += dac_energy + crossbar_energy + adc_energy

        activations = np.dot(activations, weights)

    return total_latency, total_energy

def main():
    sweep_bits = range(2, 13)
    results = []

    for bits in sweep_bits:
        latency, energy = simulate(dac_bits=bits, adc_bits=bits)
        results.append({
            'Resolution (bits)': bits,
            'Total Latency (ns)': latency,
            'Total Energy (pJ)': energy
        })

    df = pd.DataFrame(results)
    print(df.to_string(index=False))

    df.plot(x='Resolution (bits)', y='Total Latency (ns)', marker='o', title='Latency vs DAC/ADC Resolution')
    plt.grid(True)
    plt.tight_layout()
    plt.savefig("latency_vs_bits.png")
    plt.close()

    df.plot(x='Resolution (bits)', y='Total Energy (pJ)', marker='o', title='Energy vs DAC/ADC Resolution')
    plt.grid(True)
    plt.tight_layout()
    plt.savefig("energy_vs_bits.png")
    plt.close()

if __name__ == "__main__":
    main()
```

![non-linear sweep](https://github.com/sweeksBigBlue/AI_Hardware/blob/feat/doc/proj/hw/latency_vs_bits.png)

Wonderful, so I'm seeing that for a 10 to 12 bit resolution I can expect north of 60ns of latency time PER ADC and DAC. This is an idealized assumption
but gives some working benchmarks. I will probably stick to literature for my final analysis, but this is a good jumping off point and allows some
reference for me on where the final measurement results will land. I needed to know this and now I'm glad I do and like what I am seeing moving forward
with this project.

I want to get some more simulation results before I jump directly into Spice however, just to be a bit more thorough. The more results and data I have
the better chance I have of building confidence in myself that I have actually done the work I planned to.

"Okay, that looks better. How does this affect our timing from our previous batch script? Can we make a new script where we can see our new latency with the non-linearity timing we got from this for our ADC/DACs?"

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Non-linear ADC/DAC latency parameters
DAC_LATENCY_PER_BIT_NS = 0.4
DAC_ENERGY_PER_BIT_PJ = 0.01
ADC_LATENCY_PER_BIT_NS = 1.0
ADC_ENERGY_PER_BIT_PJ = 0.05
CROSSBAR_LATENCY_NS = 2.0
CONDUCTANCE_ON = 1 / 24e3
CONDUCTANCE_OFF = 1 / (24e3 * 100)
CROSSBAR_VOLTAGE = 0.5
CROSSBAR_PULSE_WIDTH_NS = 2.0

input_dim = 84

weight_matrices = [
    np.random.rand(84, 256),
    np.random.rand(256, 256),
    np.random.rand(256, 4)
]

def nonlinear_dac_latency(bits):
    return DAC_LATENCY_PER_BIT_NS * bits ** 1.05

def nonlinear_adc_latency(bits):
    if bits <= 6:
        return ADC_LATENCY_PER_BIT_NS * bits
    else:
        return 6 * ADC_LATENCY_PER_BIT_NS + ((bits - 6) ** 1.5)

def simulate_batch(batch_size, dac_bits=10, adc_bits=10):
    input_batch = np.random.rand(batch_size, input_dim)
    total_latency = 0
    total_energy = 0
    activations = input_batch

    for weights in weight_matrices:
        N, M = weights.shape
        dac_latency = nonlinear_dac_latency(dac_bits)
        dac_energy = batch_size * N * dac_bits * DAC_ENERGY_PER_BIT_PJ
        crossbar_latency = CROSSBAR_LATENCY_NS
        avg_conductance = (CONDUCTANCE_ON + CONDUCTANCE_OFF) / 2
        crossbar_energy = (batch_size * N * M * (CROSSBAR_VOLTAGE ** 2) * avg_conductance * (CROSSBAR_PULSE_WIDTH_NS * 1e-9)) * 1e12
        adc_latency = nonlinear_adc_latency(adc_bits)
        adc_energy = batch_size * M * adc_bits * ADC_ENERGY_PER_BIT_PJ

        total_latency += dac_latency + crossbar_latency + adc_latency
        total_energy += dac_energy + crossbar_energy + adc_energy

        activations = np.dot(activations, weights)

    return total_latency, total_energy

def main():
    batch_sizes = [128, 512, 1024, 2048]
    results = []

    for batch in batch_sizes:
        latency, energy = simulate_batch(batch)
        results.append({
            'Batch Size': batch,
            'Total Latency (ns)': latency,
            'Total Energy (pJ)': energy
        })

    df = pd.DataFrame(results)
    print(df.to_string(index=False))

    df.plot(x='Batch Size', y='Total Latency (ns)', marker='o', title='Latency vs Batch Size (Non-linear DAC/ADC)')
    plt.grid(True)
    plt.tight_layout()
    plt.savefig("batch_scaling_summary.png")
    plt.close()

    df.plot(x='Batch Size', y='Total Energy (pJ)', marker='o', title='Energy vs Batch Size')
    plt.grid(True)
    plt.tight_layout()
    plt.savefig("batch_energy_summary.png")
    plt.close()

if __name__ == "__main__":
    main()
```

Giving the same graph as above:

![Duplicate latency](https://github.com/user-attachments/assets/ab854cfb-711e-4298-8c23-8353e13e28f6)

Now I noticed it didn't change the title but this looks exactly the same. Should I be seeing a difference? Part of me thinks no since the non-linearity
should not be affected since once we have our set latency it should hold, also our ADC/DACs are not that big of a hit compared to the size. So let me
ask. (Note: it did shift up, but its flat across batches)

"This is the total through all the cross-bars from the above script? help explain this to me please in detail."

First ChatGPT responded with the code and its actual inner workings

![What is happening](https://github.com/user-attachments/assets/e6056de2-a423-474f-9c97-b8cae5857891)

Okay that is simple enough but that doesn't explain for me why the graph is flat. I want to confirm what the machine is thinking to what my analysis of
the data is. I don't want to move forward and have the same failed experience I had with the SystemVerilog modules I tried to build. So this is what
the LLM (ChatGPT) has to say about the flat line across batches.

![Why batch latency is flat for no-linear behavior](https://github.com/user-attachments/assets/ba26ffe2-7a7a-4ab0-afd9-59a92cea8072)

Perfect, this matches up with my intuition of what I thought should happen and what the results are giving me. Great, now lets add noise to the system.
Ideally noise should affect energy and accuracy and latency (since current is current we've just added perturbation to it). So let us add that in here
and see what the graphs tell us.

```python
import numpy as np
import matplotlib.pyplot as plt

# Constants
CROSSBAR_LATENCY_NS = 2.0
CROSSBAR_VOLTAGE = 0.5
CROSSBAR_PULSE_WIDTH_NS = 2.0
CONDUCTANCE_ON = 1 / 24e3
CONDUCTANCE_OFF = 1 / (24e3 * 100)

# Nonlinear latency models
def nonlinear_dac_latency(bits):
    return bits ** 1.05 * 0.4

def nonlinear_adc_latency(bits):
    if bits <= 6:
        return bits * 1.0
    else:
        return 6 + (bits - 6) ** 1.5

# Simulate a single layer with noise
def simulate_layer_with_noise(N, M, batch_size, dac_bits, adc_bits, noise_std):
    # Latency
    dac_latency = nonlinear_dac_latency(dac_bits)
    crossbar_latency = CROSSBAR_LATENCY_NS
    adc_latency = nonlinear_adc_latency(adc_bits)
    total_latency = dac_latency + crossbar_latency + adc_latency

    # Energy with perturbation
    avg_conductance = (CONDUCTANCE_ON + CONDUCTANCE_OFF) / 2
    perturbation_factor = 1 + np.random.normal(0, noise_std)
    crossbar_energy = (batch_size * N * M *
                       (CROSSBAR_VOLTAGE ** 2) *
                       avg_conductance *
                       (CROSSBAR_PULSE_WIDTH_NS * 1e-9)) * 1e12 * perturbation_factor

    return total_latency, crossbar_energy

# Sweep across noise levels
noise_levels = np.linspace(0.0, 0.2, 10)
batch_size = 1024
dac_bits = 10
adc_bits = 10

layer_shapes = [(84, 256), (256, 256), (256, 4)]
results = []

for noise in noise_levels:
    total_latency = 0
    total_energy = 0
    for N, M in layer_shapes:
        layer_latency, layer_energy = simulate_layer_with_noise(N, M, batch_size, dac_bits, adc_bits, noise)
        total_latency += layer_latency
        total_energy += layer_energy
    results.append((noise, total_latency, total_energy))

results = np.array(results)

# Plotting
plt.figure()
plt.plot(results[:, 0], results[:, 1], marker='o', label="Total Latency (ns)")
plt.title("Latency vs Noise Std. Dev. (batch=1024)")
plt.xlabel("Noise Std. Dev.")
plt.ylabel("Latency (ns)")
plt.grid(True)
plt.legend()
plt.tight_layout()
plt.savefig("latency_vs_noise.png")

plt.figure()
plt.plot(results[:, 0], results[:, 2], marker='s', label="Total Energy (pJ)", color='orange')
plt.title("Energy vs Noise Std. Dev. (batch=1024)")
plt.xlabel("Noise Std. Dev.")
plt.ylabel("Energy (pJ)")
plt.grid(True)
plt.legend()
plt.tight_layout()
plt.savefig("energy_vs_noise.png")
```

![Plot 1](https://github.com/user-attachments/assets/ba0da720-d8e2-46b0-8398-6403f7e5ab88)
![Plot 2](https://github.com/user-attachments/assets/92808385-b861-46d1-9abf-54077ce90b6d)

Wonderful! The assumption are as I thought. The noise on the line has some effects on our energy consumption based on STD but the overall noise added
to the system does nothing to affect latency. What I would expect from an analog system. I can feel I'm getting close to actually running some real SPICE
modules to solve these problems. But, this is an co-design class where I am trying to use the LLM to my advantage. So I ask it what we should run before
we can check mark moving onto the final design. So lets ask it!

"Okay, what else should our simulator scripts have that would make for a good detailed analog representation before we move onto LTSpice?"

And it gives quite the feedback! Rather than try to list out every response possibility here, I will let you see directly on how it responded.

![suggestions 1 - 3](https://github.com/user-attachments/assets/e4ec76d0-150f-4d58-b113-958e918078c3)
![Suggestions 4 - 6](https://github.com/user-attachments/assets/56750fbb-a854-4080-a844-eef04c956ad5)

Wow that was way more than I was expecting (though I laugh that ChatGPT can't think beyond six steps). So we have that data but I don't agree with all of
it, a lot of this just isn't necessary or feasible for an 11 week design class let alone for simulation work that doesn't lead to any actual useful
design on the chiplet. But there are somethings here I want to look at like quantization and IR drop as those I think might actually affect the latency
of the system.

"Okay remember the above, lets do as many of these as we can. Lets start with you writing me a python script to account for our quantization noise and lets make sure the model matches. Maybe sweep across bit levels for that too"

Which produces the following graphs and code.

```python
import numpy as np
import matplotlib.pyplot as plt

# Constants for voltage range
V_RANGE = 1.0  # Assume DAC/ADC maps from 0 to 1V
CROSSBAR_LATENCY_NS = 2.0
CROSSBAR_PULSE_WIDTH_NS = 2.0
CONDUCTANCE_ON = 1 / 24e3
CONDUCTANCE_OFF = 1 / (24e3 * 100)
BATCH_SIZE = 1024
INPUT_DIM = 84
OUTPUT_DIM = 256

# Non-linear latency models
def nonlinear_dac_latency(bits):
    return bits ** 1.05 * 0.4

def nonlinear_adc_latency(bits):
    if bits <= 6:
        return bits * 1.0
    else:
        return 6 + (bits - 6) ** 1.5

# Quantization noise function
def quantization_noise_std(bits, v_range=V_RANGE):
    v_lsb = v_range / (2 ** bits)
    return v_lsb / np.sqrt(12)  # Standard deviation of uniform distribution

# Simulate a layer with quantization noise effects
def simulate_layer_with_quantization(N, M, batch_size, dac_bits, adc_bits):
    # DAC and ADC timing
    dac_latency = nonlinear_dac_latency(dac_bits)
    crossbar_latency = CROSSBAR_LATENCY_NS
    adc_latency = nonlinear_adc_latency(adc_bits)
    total_latency = dac_latency + crossbar_latency + adc_latency

    # Noise standard deviations
    dac_noise_std = quantization_noise_std(dac_bits)
    adc_noise_std = quantization_noise_std(adc_bits)

    # Simulate quantization noise effects on energy
    avg_conductance = (CONDUCTANCE_ON + CONDUCTANCE_OFF) / 2
    effective_energy_noise_factor = 1 + np.random.normal(0, (dac_noise_std + adc_noise_std))

    total_energy = (batch_size * N * M *
                    (V_RANGE ** 2) *
                    avg_conductance *
                    (CROSSBAR_PULSE_WIDTH_NS * 1e-9)) * 1e12 * effective_energy_noise_factor

    return total_latency, total_energy, dac_noise_std, adc_noise_std

# Sweep bit precision
bit_range = np.arange(2, 13)
latencies = []
energies = []
dac_noise_vals = []
adc_noise_vals = []

for bits in bit_range:
    latency, energy, dac_noise, adc_noise = simulate_layer_with_quantization(
        INPUT_DIM, OUTPUT_DIM, BATCH_SIZE, bits, bits
    )
    latencies.append(latency)
    energies.append(energy)
    dac_noise_vals.append(dac_noise)
    adc_noise_vals.append(adc_noise)

# Plot latency
plt.figure()
plt.plot(bit_range, latencies, marker='o', label="Total Latency (ns)")
plt.title("Latency vs Bit Precision (with Quantization Noise)")
plt.xlabel("Bit Precision (DAC = ADC)")
plt.ylabel("Latency (ns)")
plt.grid(True)
plt.legend()
plt.tight_layout()
plt.savefig("latency_vs_bits_quant_noise.png")

# Plot energy
plt.figure()
plt.plot(bit_range, energies, marker='s', label="Total Energy (pJ)", color='orange')
plt.title("Energy vs Bit Precision (with Quantization Noise)")
plt.xlabel("Bit Precision (DAC = ADC)")
plt.ylabel("Energy (pJ)")
plt.grid(True)
plt.legend()
plt.tight_layout()
plt.savefig("energy_vs_bits_quant_noise.png")
```

![Latency of Quantization](https://github.com/user-attachments/assets/3f3b8c25-3d41-416a-8517-0d610129df82)
![Energy of Quantization](https://github.com/user-attachments/assets/14d958f7-2677-40dc-9f02-10bc5931dd33)

Okay, so quantization is going to be an issue, and will add about 25 ns of overhead to our already 60+ nanoseconds of time. So that is good to know but
my guess is will be pretty insufficient for what we are looking for. So we have that now. Last thing to check is the IR drop.

"Okay, now can you write me a script that handles the IR drop for our system? I want this as a script I can run locally please, and graphs for the system as a whole and individual cross bars please."

```python

import numpy as np
import matplotlib.pyplot as plt

# -------------------------------
# Configuration Parameters
# -------------------------------
V_IN = 1.0  # Input voltage applied to rows (V)
R_LINE_PER_CELL = 5.0  # Wire resistance per cell segment (Ohms)
G_ON = 1 / 24e3        # Conductance of ON state
G_OFF = 1 / (24e3 * 100)  # Conductance of OFF state
PULSE_WIDTH_NS = 2.0
V_DROP_TOLERANCE = 0.05  # Max allowable IR drop before failing spec (as fraction of V_IN)

# Define network layers (e.g., NeRF MLP)
LAYER_DIMS = [(84, 256), (256, 256), (256, 4)]

# -------------------------------
# IR Drop Model for One Crossbar
# -------------------------------
def simulate_crossbar_ir_drop(N, M, g_on, g_off, r_line):
    # Assume 50% of devices ON, 50% OFF randomly distributed
    conductances = np.random.choice([g_on, g_off], size=(N, M))

    v_actual = np.zeros(N)
    total_current = 0.0
    total_energy = 0.0
    v_drops = []

    for i in range(N):
        # IR drop from row wire resistance
        r_row = i * r_line
        v_drop = r_row * np.sum(conductances[i]) * V_IN
        v_applied = V_IN - v_drop
        v_actual[i] = max(v_applied, 0)
        v_drops.append(v_drop)

        row_current = np.sum(conductances[i]) * v_actual[i]
        total_current += row_current

        # Energy = V * I * t (t in seconds)
        total_energy += v_actual[i] * row_current * (PULSE_WIDTH_NS * 1e-9)

    avg_v_drop = np.mean(v_drops)
    max_v_drop = np.max(v_drops)
    ir_drop_ok = (max_v_drop / V_IN) <= V_DROP_TOLERANCE

    return avg_v_drop, max_v_drop, total_current, total_energy * 1e12, ir_drop_ok

# -------------------------------
# Run Simulation for All Layers
# -------------------------------
layer_results = []
total_energy = 0
layer_names = []

for idx, (N, M) in enumerate(LAYER_DIMS):
    avg_vdrop, max_vdrop, total_current, energy, ok = simulate_crossbar_ir_drop(N, M, G_ON, G_OFF, R_LINE_PER_CELL)
    layer_results.append((avg_vdrop, max_vdrop, total_current, energy, ok))
    total_energy += energy
    layer_names.append(f"Layer {idx+1} ({N}x{M})")

# -------------------------------
# Plotting Per-Crossbar IR Drop
# -------------------------------
layer_results = np.array(layer_results)
plt.figure()
plt.plot(layer_names, layer_results[:, 0], marker='o', label='Avg Vdrop (V)')
plt.plot(layer_names, layer_results[:, 1], marker='s', label='Max Vdrop (V)')
plt.ylabel("Voltage Drop (V)")
plt.title("IR Drop per Crossbar Layer")
plt.grid(True)
plt.xticks(rotation=30)
plt.legend()
plt.tight_layout()
plt.savefig("ir_drop_per_layer.png")

# -------------------------------
# Plotting Total Energy
# -------------------------------
plt.figure()
plt.bar(layer_names, layer_results[:, 3], color='orange')
plt.title("Energy Consumption per Crossbar Layer")
plt.ylabel("Energy (pJ)")
plt.xticks(rotation=30)
plt.grid(True)
plt.tight_layout()
plt.savefig("energy_per_layer_ir.png")

print("✅ IR drop simulation complete.")
print("Total energy across all layers: {:.2f} pJ".format(total_energy))
```

![IR Drop](https://github.com/user-attachments/assets/65972bf8-30ee-45c2-99d1-98f75d0ceb99)

A quick check with ChatGPT and this is the correct results we should be seeing. So we can expect an average of a volt or 2 to drop across our system
so we need to keep track of that. This means we could have real integrity losses if we are not careful with our crossbar design as our ADCs could miss
or misinterpret vital data for our inference. So we can assume that our accuracy will take a hit with this design. That is definitely a tradeoff I need
to keep in mind when I'm looking at the system.

So I have my simulation, few! That was a lot of work. Now it is time to put the petal to the metal and do some hardware testing! Wonderful! It is now
time to actually start applying a single 256x256 crossbar to LTSpice. I am doing this because the results will look the same, I only need 3, and I can
just build three and have some wasted space on the 86 MLP layer. I can then have ChatGPT extrapolate the math to our system and get a rough estimate
from a single real simulation to get the latency of the system. This seems acceptable to me. But it has been a while since I've done SPICE simulation,
so lets get ChatGPT to help me.

"Okay, do you think we can create an LTSpice netlist that can simulate these results for me? Help me understand:
* How to run this
* How to interpret the results
* What should I expect to see
* How I can provide feedback to you"

Below are the responses given by my grand robot that is starting to feel like my junior engineer.

![LTSpice1](https://github.com/user-attachments/assets/9026615c-0dee-482a-b470-79447a52d903)
![LTSpice2](https://github.com/user-attachments/assets/4b3c09e2-88be-49eb-81f6-b869e693b799)
![LTSpice3](https://github.com/user-attachments/assets/8f9131c2-f3ac-4155-8abf-e63de8c03a4a)

Hey, look it is a nice even response of 5 (kind of annoying) but that is funny. But this seems reasonable to me, this is where I want to be and I'm
remembering how I used to mess around with the SPICE simulator. So I need to take this further and really get a 256x256 working. I could get the
latency simulation up and running but I want to start with the just a normal simulation so that I can verify that behavior looks correct so I ask for the netlist! (Note: I will only be pasting the links to the final Netlist used. This is done to avoid wrecking my repo with massive netlist that didn't
work and weren't up to speed. I needed Git LFS to be able to handle these files and prefer not having such massive repos in my repository. Thank you
for understanding and sorry for the wall of text with very little visual information of boring netlist. Now back to regular viewing pleasure!)

"Yes, let us start with this"

So I get a 256x256 netlist from ChatGPT and I go run it! And...what is this?
```text
C:\Users\sweeks\Downloads\nerf_crossbar_256x256_annotated.net(270): Expected device instantiation or directive here.
.probe V(col0)                ; Probe output voltage
^^^^^^^^^^^^^^
C:\Users\sweeks\Downloads\nerf_crossbar_256x256_annotated.net(272): Expected device instantiation or directive here.
.probe V(col1)                ; Probe output voltage
^^^^^^^^^^^^^^
C:\Users\sweeks\Downloads\nerf_crossbar_256x256_annotated.net(274): Expected device instantiation or directive here.
.probe V(col2)                ; Probe output voltage
^^^^^^^^^^^^^^
```
And this is just as simple paste in of the errors, it goes on for 256x256 connections! So I ask ChatGPT what is going on. I want to be able to probe
the system and this isn't great. It also takes minutes to run the simulation and graph results, so this isn't good for me. So why did we hit this? Well
ChatGPT gives me the following reasons:

(1) LTSpice doesn't support the .probe syntax. This is an NSpice and HSpice construct. I have no idea why it generated it then? We are not off to a great
start.

(2) It used a library file for the memristor that doesn't exist. Anywhere. It is not an LTSpice library and I can't find any sort of library to download
that can solve this problem. In fact, I couldn't find a representation anywhere (I would like to note here that much later in the trimester Dr. Christof
did provide one, but at the time I did not know where one existed or how to get it).

So those are the major problems I found when running my simulation. So I began asking ChatGPT about number 2 (number 1 SHOULD be an easy fix for the LLM). And it turns out, no, it is very hard to get these. I can make them myself or I can download them from links that are very clearly hallucinated
by ChatGPT. This is not going great. So I instead flip around and ask it if we need them? Maybe we can just do a simple resistor for our crossbar as a 
first approximation and if we have time (I didn't) I could go back and try to find a true memristor. So we won't have state and non-linearity in our
behavior but that is something we can move past. So now that I know I've added further limitations to my simulation I request this.

"Okay, fix the prob issues and lets make our own idealized resistor approximation sub circuit for our memristor model (I can't find a memristor library for LTSpice and what you gave me doesn't work)"

AND it edits the wrong thing and doesn't give me out good data. Well that is a problem. So I feed it the originally wrong 256x256 it made and ask it to
fix the probe errors with the ideal resistor that will replace the memristor for the crossbar and I get the results I expect (but boy does this take a 
long time). [here is the link to the netlist for the working 256x256 voltage maeasurements](https://github.com/sweeksBigBlue/AI_Hardware/blob/feat/doc/proj/hw/nerf_crossbar_256x256_fixed.net) which produces a result that looks
like this

![Net result](https://github.com/user-attachments/assets/109e5f1b-e15a-4d5a-964b-3d1e2647716f)

I check with ChatGPT if this result looks correct.

"I can't export this, but here is a trace, what can this tell us about our latency via simulation?"

Well ChatGPT tells me the voltage is correct from the measurements we setup (and looks correct to me as we are sending pulses through it) but the latency
measurements come up with are bogus and don't look correct. I waste a Saturday fighting with ChatGPT to try to take the exported text file from the
running test and realize "wait, I should just come up with a transient simulation and export my data from that, this will give me much better proof". So
while I could post many, many ChatGPT prompts of me going nowhere I'll sum it up here concisely: just run transient simulation! So that is where I move
too!

"I need your help. You gave me a 256x256 memristor crossbar to help with my NeRF analog design. However, it is just probing voltages. Now I need a 256x256 LTSpice simulation that gives us just the latency measurements. I don't need the measurements of the voltages. Can you provide that? Here is the link to the last file you gave me as reference (hopefully you remember our NeRF work from the last couple weeks)"

ChatGPT gives me quite a wall of text.

![remember1](https://github.com/user-attachments/assets/34a50e6e-3592-48e4-9a6b-f1dadb8836d9)
![remember2](https://github.com/user-attachments/assets/93ff808b-47fa-4860-b07a-ea4daecd967a)
![remember3](https://github.com/user-attachments/assets/db8dea9e-7c94-4c8f-a870-dfcf2aa64d32)

So ChatGPT is suggesting to do a simple 10% - 90% rise measurement simulation. That makes sense to me as a good place to start. Because the full
measurement of all 256 columns took a long time, lets keep it simpler this time. We can provide the netlist that ChatGPT needs to build from but I don't
want to prescribe how many columns it needs to measure. So I keep that in mind when I prompt ChatGPT for this design.

"I am still using the model you gave me earlier. Lets do multiple column measurements, lets say 10 or 20. No specific thresholds. Here is the netlist you gave me last time: https://github.com/sweeksBigBlue/AI_Hardware/blob/main/proj/hw/nerf_crossbar_256x256_fixed.net"

It responds back with a similar response to above about how it would change things, what needs changed, and what it would do moving forward. Well, that
is good but that doesn't provide me with a netlist, but I'm glad I see that it is going to follow through with what it suggested. So I ask it this now
to get the ball rolling.

"Okay, can you provide me a .netlist that I can run in LTSpice to do what you are saying please? It is a netlist correct? It needs to stay 256x256 (again we don't need voltage probes we have a netlist for that)"

A quick glance and what it did and once again it imports a memristor library that doesn't exist anywhere on the internet! Ugh! Time to correct it and
remind it that we need to do this with ideal resistors because we can't use a memristor library that didn't exist.

"If you look in our previous netlist you gave we had to create our own resistor models since memristor_model.sub didn't exist and I couldn't find one. Can you do that again here? I've added the netlist from last time as reference to help you fix the latency one"

Wonderful! Now we have a netlist we can run. This is good news but what do I give it? Last time it requested that I give it a text file of the output
results but will it need the same thing as that this time? So I ask.

"What can I provide you to help you see if this ran correctly? What would be easiest?"

![What to give ChatGPT from LTSpice](https://github.com/user-attachments/assets/970f366d-9cf3-4cf9-96d8-7b6f396a9655)

Okay, so a long story made short I just need to give it a log! Alright lets run the netlist it provided...and it is broken.

```text
LTspice 24.1.8 for Windows
Circuit: C:\Users\sweeks\Downloads\nerf_crossbar_latency_256x256_with_model.net
Start Time: Mon May 26 13:46:40 2025
C:\Users\sweeks\Downloads\nerf_crossbar_latency_256x256_with_model.net(4): This sub-circuit name is not defined.
Xmem_r0c0 row0 y0 memristor_model
                 ^^^^^^^^^^^^^^^^
C:\Users\sweeks\Downloads\nerf_crossbar_latency_256x256_with_model.net(5): This sub-circuit name is not defined.
Xmem_r0c1 row0 y1 memristor_model
                 ^^^^^^^^^^^^^^^^
C:\Users\sweeks\Downloads\nerf_crossbar_latency_256x256_with_model.net(6): This sub-circuit name is not defined.
Xmem_r0c2 row0 y2 memristor_model
                 ^^^^^^^^^^^^^^^^
C:\Users\sweeks\Downloads\nerf_crossbar_latency_256x256_with_model.net(7): This sub-circuit name is not defined.
Xmem_r0c3 row0 y3 memristor_model
                 ^^^^^^^^^^^^^^^^
C:\Users\sweeks\Downloads\nerf_crossbar_latency_256x256_with_model.net(8): This sub-circuit name is not defined.
Xmem_r0c4 row0 y4 memristor_model
                 ^^^^^^^^^^^^^^^^
```

So I give the output back to ChatGPT and ask it what is wrong this time.

![Broken Netlist again](https://github.com/user-attachments/assets/8269c06e-b44d-457d-aecb-ebcb8426c278)

I don't know who is more to blame for it this time, me or the machine. I think me, but I now know what is broken and ask ChatGPT kindly fixes it in
place for me! But it is not human readable and doesn't have comments at all! So I ask ChatGPT to fix that and provide better comments and it does!

"Can you reformat that file in a more readable way please? Don't need to change the name of the file, just need a more readable version for me as a human"

Okay, now I have a fully commented and readable file! Now lets run this...and its broken too! 

![First Failure1](https://github.com/user-attachments/assets/7d301ab1-7eec-4fae-94ec-15bd107ce0b9)
![First Failure2](https://github.com/user-attachments/assets/666f3103-a95d-40b6-81f4-93ce8771fc17)
![First Failure3](https://github.com/user-attachments/assets/29479aa0-036b-4633-a110-6932dfb19b09)

Okay so I'm seeing latency measurement failures and it looks like that ChatGPT is pointing me to measuring the input and output voltages to get a better
idea of what the signals look like. Seems like ChatGPT is suspecting that we are not meeting our arbitrary risetime on the output or our input has bad
behavior on the pulses we are sending. So I start with the input providing the debug screenshot to ChatGPT.

![V(in)](https://github.com/user-attachments/assets/401c0d7b-dc6c-4b2c-a8f4-c7506f24a711)

So ChatGPT is telling me that this looks good which makes sense, we are seeing it rise to 1V like the input directive says (I can solve this myself but
I'm trying to use the LLM to solve these problems and guide it to where it needs to get to). So that is good, and that looks correct. So I give it the
y column measurements (3) and this is the look and response it gives me. (make note we are looking for 90% of the rise of the 0.5 V pulse and you will
see a large discrepancy).

![Output](https://github.com/user-attachments/assets/2428188c-6b6d-4a42-a263-9ee19cd82c4b)
![Output Error Reasoning](https://github.com/user-attachments/assets/e7248557-7f3c-4bb7-81aa-48a39dbb48b2)
![Possible Fix](https://github.com/user-attachments/assets/9a5f00c9-df79-408e-9449-ca39fb24dc30)

So we can see that for our total output we are expecting 90mV but are seeing 3.6mV! This is because we are using an ideal model of a long chain with
very little current generated. So the simulation model is showing way more loss than expected! So there is way more resistance in the model than it was
expecting (note I do not have the transducer amplifiers in here not thinking I'd need them and knowing we can adjust their slew rate as needed when we
design these chips. That could change this simulation but for a simple simulation model I am ignoring them for now). Okay, so we can lower the measuring
value for the transience and lowering the timing, so I ask it to just lower the resistance.

"Lets reduce the Rmem to 1k too in the file"

And our results looks correct!

![Expected results](https://github.com/user-attachments/assets/3b472181-e3a2-4127-9cca-24351afb3714)

So now we have a correct running transience model in our simulator that fully runs. So I have a working model that is good! So I give the logs to ChatGPT
and ask it to run measurements on it so I can see what the latency looks like.

"Here is the log file, give me a snippet description of the results summarization.

Also give me a graph of the latency for each column and the total latency through the cross bar we have."

And I get negative latency!

![Negative Latency](https://github.com/user-attachments/assets/8b21efcb-f367-4449-a49b-47285dfc791c)

Wait...negative latency? That isn't right! I mean, would be awesome to generate information rather then consume it and unwind time, but sadly physics at
a small scale doesn't work that way. This is probably a tooling error, something here isn't correct. So this needs to be addressed because I can't claim
success by breaking the laws of physics (or software).

"Okay we can't have negative latency, how do we fix that to a useful translation of latency time?"

![Negative Latency Issue](https://github.com/user-attachments/assets/ff073b8b-54ce-4b4a-876a-d1911118f473)

So my model is measuring latency at the 50% rise point, but since this is an ideal pulse in the simulator we are seeing data flow shifted away. So there
is a delay shift inside my measurement that isn't being accounted for. Okay that makes sense. So what is the fix?

![Negative  Latency Fix](https://github.com/user-attachments/assets/f2046991-44c4-4c46-8461-46461d4a7785)

So it can delay the start pulse, shift the measurement threshold, or parameterize the simulation. Luckily, without asking it decides to go with option 1
as that is a fairly quick and easy to read measurement. So that is what is given to me. Awesome! So I run it again and it gives good results again. The
file for this can be found [here](https://github.com/sweeksBigBlue/AI_Hardware/blob/feat/doc/proj/hw/nerf_crossbar_latency_256x256_FIXED_SUBCKT.net). But
I notice a problem, there is no point of getting the latency data yet because we do not have any capacitors representing our ADC models, that is bad. I
really won't get a good simulation result without that. So I ask it to fix that for me.

"Awesome, keep this change, but now lets add capacitors to the column outputs to simulate our ADCs to get a true measurement output. So, I want the ADC representation at the end of the column."

It returns with this [file](https://github.com/sweeksBigBlue/AI_Hardware/blob/feat/doc/proj/hw/nerf_crossbar_latency_256x256_ADCcap.net) and I provide
the logs and again request ChatGPT to summarize the latency results for me. I request it as a line plot just because I'm a visual learner. Remember that
this version is only measuring 20 columns since I wanted to speed up prototyping and feedback results.

![Latency for ADC+Xbar limited](https://github.com/user-attachments/assets/cb0bccca-6e27-4e9c-a6dd-73fa03d85588)

Okay, so roughly 0.304 ns or 304 ps per column! Dang that is quite the speed-up! And surprisingly very close to the literature review that ChatGPT did
for me way back at the beginning of this blog that we discussed. Okay, so things are matching up somewhat with expectations. So I request the following

"Perfect, lets now extend what we have here to measure the full 256x256 cross bar please! So we can get the total latency measurements"

Which provides the following [file](https://github.com/sweeksBigBlue/AI_Hardware/blob/feat/doc/proj/hw/nerf_crossbar_latency_256x256_ADCcap_FULL.net)
and I run the results and provide the log to ChatGPT. Now I'm going to look for graphing and analytic data. I want to see what our actual speedup is
so I need some analyzed analytical results!

"Here is the ADC cap log file. I want you to do 3 things for me:
1) Analyze this for me for each cross bars latency and total latency time
2) Can you please give me a graph
3) Can you create a python script that will generate a pretty terminal output with necessary latency data like latency per cross bar, total inference latency, and anything else you can think of"

![Total Xbar latency](https://github.com/user-attachments/assets/66c65890-ed25-4947-b11e-9fdac3ae7889)

So latency didn't change, that is a good thing! So we didn't have any odd behavior transition form one to the other. How about the final total output, what does ChatGPT provide there?

![Latency Results](https://github.com/user-attachments/assets/0fae85b6-2ce2-4eff-99dd-c665b18899eb)

Great! But when I look at the python plotter it gave me its just hardcoded. That is NOT what I want. That is cheating and leads to no ability for others
to analyze my results. I want to be able to give a log of transient measurement data and get out this same terminal print. This is for possible future
iterations or for others to use. So I request this fix.

"Sorry, the python script I want will take in the log file I provided and then provide those results"

ChatGPT gives me the results I wanted and even provides the correct running behavior.

```bash
python3 parse_latency_log.py nerf_crossbar_latency_256x256_ADCcap_FULL.log
```

```python
#!/usr/bin/env python3
import re
import sys

def parse_log(filename):
    latencies = []
    with open(filename, 'r') as f:
        for line in f:
            match = re.match(r'latency_y\d+\s*=\s*([-eE0-9.]+)', line)
            if match:
                latencies.append(float(match.group(1)) * 1e9)  # convert to ns
    return latencies

def print_summary(latencies, filename):
    total_latency_ns = sum(latencies)
    average_latency_ns = total_latency_ns / len(latencies) if latencies else 0

    print("\n=== Memristor Crossbar Latency Summary ===")
    print(f"Log file processed            : {filename}")
    print(f"Number of Columns Measured   : {len(latencies)}")
    if latencies:
        print(f"Latency per Column (first)   : {latencies[0]:.3f} ns")
    else:
        print("Latency per Column (first)   : N/A")
    print(f"Total Inference Latency      : {total_latency_ns:.3f} ns")
    print(f"Average Column Latency       : {average_latency_ns:.3f} ns")
    print("===========================================\n")

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: python3 parse_latency_log.py <log_file>")
        sys.exit(1)

    latencies = parse_log(sys.argv[1])
    print_summary(latencies, sys.argv[1])
```

![print results](https://github.com/user-attachments/assets/0eb17c49-ab94-4e68-bf12-2381fe278c60)

Great! I have a fully working analog chiplet! I wont' be designing the DSP as mentioned above but to reiterate here that is a solved problem and can
talk to this part of the chiplet over DAC/ADCs. Wonderful! The hardware part is built! It is time to analyze the results!

## Results and Analysis

Now I want to begin analyzing the data. I have my output screenshots for the software profiler, the simplified graphic that I had ChatGPT generate from
that with the specific bottleneck, and my analog timing calculations and how they were done. So, I have something! So I start off simple and ask ChatGPT:

"Perfect, how does this compare to our sw nerf measurements if this replaced the inference steps?" (Note: I give it these screenshots of course).

![False Speedup](https://github.com/user-attachments/assets/90d53ab8-e412-4647-9026-7ca3d00b174b)

Wow that is an excellent speedup and the math checks out right?! No. This is clearly a single sample and has not considered the entire chain of crossbars
needed to do a full inference pass in comparison to the GPU. So we are not comparing apples to oranges here. We see what a single sample is but I want to
know what the entire speedup is across the entire chain. So this is something nice and I like the looks of it but it doesn't provide the results I'm
looking for. I want the entire inference stages latency to be measured and compared against.

"Can we update your analysis for added expected times for all the passes of our NeRF (5->84->256->256->4) which includes our crossbar including latency time to change out crossbar resistance and expected ADC/DAC delay times?

Please provide empirical sources and where you got them. Site your sources please."

We are not going to be skipping any beats here. This is my evidence that what I did mattered! So this is very important to do correctly.

![Second Pass1](https://github.com/user-attachments/assets/1759d587-5b78-45c9-a6fe-beddff129eae)
![Second Pass2](https://github.com/user-attachments/assets/0bd971bb-424a-438f-9911-01c34e42500a)
![Second Pass3](https://github.com/user-attachments/assets/b01c659b-8329-4642-adc6-ac56786d46dd)

Okay I see that we are getting about 5ns and 7ns for our DAC/ADC. This is faster than what we measured and it is clear that we are only assuming a single
pass for this and one column. I did not catch this at the time and silly me I asked it to generate a [report](https://github.com/sweeksBigBlue/AI_Hardware/blob/feat/doc/proj/Overleaf_MLP_Crossbar.pdf) for me that was very wrong. Oopsies! That isn't what I wanted! Okay, I caught this a day later and realized it wasn't taking the entire system into account! It was only accounting for a single column, so that isn't good!

"Is this the total latency though? We have ~78ns of delay for our entire 256x256 measurement and need all the DACs and ADCs adding up. So how did you come to this where you are just looking at a single column per layer?"

![Response to fix](https://github.com/user-attachments/assets/37c9914e-fa54-4271-81e0-c7331cf1f00a)
![Reasoning](https://github.com/user-attachments/assets/f35f234c-220d-46e9-8db2-a336d27f7e02)

We see that ChatGPT is handwaving away the nanoseconds but we know roughly we have ~80ns of overhead from our DAC/ADC from our measurements so that takes
us from ~312 ns to 232 ns or an error of ~25%. Not insignificant but not huge. We will keep that in our back pocket. But it is good to know that the error is there and all that but the assumptions for the ADC/DAC seem sufficient for what ChatGPT is taking in which is the greater time of each crossbar
column. So I request a speedup measurement.

"Okay, now what is the latency speedup of the MLP for inference? Use the 312ns analysis we got"

![Speedup](https://github.com/user-attachments/assets/89ff2a37-be46-4746-91a5-ba97d51cbb71)

Wonderful! According to the simple extrapolation math done here by ChatGPT and above we get a ~94x speedup! Because of our simulation results it is
probably closer to 60-50x for the ADC bit widths we want but this is wonderful! We didn't just speedup a CPU, we increased its performance latency
over that of a GPU per sample! But what are our power and area results?

"Yeah, lets add area/power/latency tradeoffs but tell me how you are getting the area and power. And please provide a table"

![PPA](https://github.com/user-attachments/assets/7175316a-ea32-4b30-bc03-22fe3ec975b2)

Ignoring the speedup here, each crossbar (and we only need 3) drops our power consumption from 400mW to to 0.04mW! 

![Coding example](https://github.com/user-attachments/assets/68830b4d-8d65-4bbd-b96a-a003a6a582e2)

That is quite the increase! So we've accelerated our system by a non-insignificant amount over a GPU and saved power in the processes per sample! This is
great for what we want! But of course, there are tradeoffs here, and non-insignificant ones that I'd like to discuss. "There is no free lunch". (Note: I created multiple summaries under the project header that can be found and read with citations of where ChatGPT got its results).

So I am comfortable saying my project was a successes, keeping everything else the same I saw a 50-90x speedup of the MLP inference forward pass which
was the goal of the project. I also saw a massive reduction of power per sample from 400mW --> 0.04mW from the GPU to my resistive crossbar. But, as I
said above there is no free lunch. For massive gains in speed and performance per area I gave up flexibility. This chipset will need the weights
(memristors) to be reprogrammed or reset for each new image that comes in from the DSP. That means the first rendering of a new image set will have
substantial decrease in performance the first time through than a massive speedup, a latency bump you would not notice with the traditional GPU. I also
have not reduced power overall for NeRF systems as training will still need to be done on a massive GPU server farm, have the weights and data transferred to the DSP and the weights configured on the crossbars. Furthermore, I do not account for noise in the system that will decrease the quality
of the 3D rendering. I have no way of actually comparing rendering quality through simulation, but inaccuracies in manufacturing and the noise of the
DACs will surely lead to less high quality images that a GPU can produce with precise measurement. I also sacrificed manufacturing ease of use and added
complexity overhead by doing a mixed-signal approach. So now we will have multiple different manufacturing variants, sizes, and interconnects to deal with at the structural level that I do not have the expertise or time to analyze and give good assessments for. This clearly creates known-unknowns as well as unknown-unknowns. I have no great way to account for these in my final analysis and speed-up, but it is possible that my base case scenario
I'm reproducing the speed of a GPU with reduced power. Still a win, but a major question for manufacturing and costs because this product that I have
accelerated (embedded NeRF processing) will not be selling in high quantities. At that point, a simple FPGA design with some analog computing could have
similar results. I also did not develop a total ASIC benchmark. It is possible this performs as well or with better resolution than my analog chiplet
design proved here. If that is the case, the added complexity of my design is unnecessary. These major considerations allow me to say I found "success"
in terms of this class, AI Hardware 510, but leaves many necessary questions to be answered to consider this a final product.

### Future Work
In the future I would like to see this project include a fully functional ASIC solution with synthesis and cocotb to compare against the mixed-signal
solution. I would also like to create or find a good memristor library design in SPICE to re-run the design with to see about future improvements and
also see how state can be used to speed-up reprogramming as necessary. Memcapacitors should also be tried to evaluate more fully the fine tuning and
control capable of the system. I would also like to run a fully flushed out simulation with a representative DAC, ADC, and transducers to see if any
significant timing issues can be run. RC extraction should be done on columns and a transient ADC model should be analyzed with this loading for a 
10 and 12 bit idealized model to see how loading might affect sampling rates further, and a real DSP chip should be brought up with sampling timings
in the lab with a function sine wave generator to do benchmark measurements to verify real life criteria. This information should then be synthesized
and compared against the naive model presented in my above findings to find where the project actually stands. Literature review should be further
executed to se if there are novel mixed-signal designs that might favor a newer method of data transfer. Buffer capacity for the DSP should be analyzed
as well as DMA (direct memory access) speeds for complete comparison of end-to-end MLP analysis. Sandia National Laboratories xspice and memristor
simulators should be tried and acknowledged beyond LTSpice usage.

### Article References and Documents Used or Tried Through This Course
https://arxiv.org/pdf/2304.10050

https://arxiv.org/pdf/2210.00379

https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9716051

file://wsl.localhost/Ubuntu/home/sweeks/DNN_NeuroSim_V2.1_AI_HW/Documents/DNN%20NeuroSim%20V2.1%20User%20Manual.pdf

https://ieeexplore.ieee.org/document/9516738

https://arxiv.org/abs/2003.08934

https://arxiv.org/abs/2306.03000

https://arxiv.org/abs/2010.07492

https://dl.acm.org/doi/10.1145/3528223.3530127

