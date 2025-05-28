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