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


