Welcome to the AI_Hardware wiki!

# Week 1 Challenge/Hackathon

## Challenge 1

For the first challenge 1 I read through the IRDS paper. Specifically I went closely through sections 3 and 4. My interest was mostly with 
the extension of CMOS and the dynamic systems for non-traditional compute. My largest interest was with Carbon Nanotubes technology,
MEMS transistors, analog computing, and quantum computing. These have always interested me as an engineer and it was fun to see what papers
have been worked on and what the current findings are. The papers did a good job of surmising why these technologies are currently interesting
and where the pain points for these technologies are. It was fun to read where the technology is going and what work is being done, though I need
to finish with section 5 for my own personal interest.

## Challenge 2

Compared to challenge 1 and 3, this was not as an interesting paper to me personally. It was a good essay on where dynamic computing and computing
systems for non-traditional compute were in 2010. Some of these have fallen off from challenge 1 and some have had some great gains. There was
good discussion on the research and findings in its survey, but it felt very shallow in its discussion of chaotic analysis for new forms of
computing. I wish information theory had been discussed more, including encoding theory and how it would relate to new computing paradigms and what
those papers were seeing. I'm curious about putting this paper in ResearchRabbit and see what analysis it returns on other papers that expanded on this.
I would have liked more of a rigorous mathematical treatment of the material, equations and formulations were discussed but never expanded in any
useful manner for those of us who are not enlightened in this field of study. It seems promising academically, but the overall analysis seems
fairly weak for what I had expected after challenge 1.

## Challenge 3

I used an LLM to generate not only physical systems that could solve differential equations (it gave all the usual suspects: mass-sprint, RLC, 
Soap, Quantum Entanglement, etc), but also to give my scientific papers that are well sourced that discuss these applications and their use in
dynamic computing. I chose this because I found that this was an interesting topic in challenges 1 and 2 of this week. I also felt it could help
reinforce for me further the learning of the previous 2 challenges for this week. Below is attached the transcript with citations as provided by
ChatGPT. I did not edit this or ask for editing in anyway, as I want to see how it does this in one pass and what my expectations can be for future
work.

[Physical System Transcript](https://github.com/sweeksBigBlue/AI_Hardware/blob/main/doc/transcripts/physical_systems_computation.md)

As we can see, it is very poorly formatted for GitHub for a Markdown file. Trying to see if it can make one specifically for GitHub.

I had it generate further changes, one formatted for GitHub and one formatted as a PDF, both with the same professional paper standards I wanted.
Here below are those changes

[Physical System GitHub Markdwon](https://github.com/sweeksBigBlue/AI_Hardware/blob/main/doc/transcripts/physical_systems_computation_github.md)

[Physical System PDF transcript](https://github.com/sweeksBigBlue/AI_Hardware/blob/main/doc/transcripts/physical_systems_computation.pdf)

## Challenge 4

For these challenges I am using the free version of ChatGPT. Most students and hobbyist don't have the money/time to invest into a full LLM. I am curious on how well this performs.

In recreating the paper I wanted to ask ChatGPT what a leaky integrate and fire (ILF) neuron is, and to explain it mathematically. The answer looks very similar to a capacitor and seems different (quite different) from what we saw on the John Hopkins paper. This gave me the following results of an explanation.

![ChatGPT ILF](https://github.com/user-attachments/assets/a74f805f-e057-4cf9-ba27-d804e891f4da)

I then queried what a refractory time was, as this wasn't very clear to me. I wanted a mathematical understanding even if I won't need it for the paper perse.

![Refractory Part 1](https://github.com/user-attachments/assets/77f714df-91dc-46b5-9701-ba3fa6ade64e)
![Refractory Part 2](https://github.com/user-attachments/assets/a88bc522-1cf6-4ef5-b4b4-dcb6def11b2b)

Starting with I used the same prompt as they did for the paper, with the exception that I asked for my results in SystemVerilog:
"Can you write a systemverilog module for a spiking leaky integrate
and fire neuron? Please include a multibit current input and a refractory period."

Below is the code result it gave me:
`module lif_neuron #(
    parameter int WIDTH = 16,       // Bit width of the potential and current
    parameter int V_THRESHOLD = 30000,  // Spike threshold
    parameter int LEAK_FACTOR = 100,  // Leakage per clock cycle
    parameter int REFRACTORY_PERIOD = 10  // Number of clock cycles neuron is inactive after spike
) (
    input  logic clk,          // Clock signal
    input  logic rst,          // Reset signal
    input  logic signed [WIDTH-1:0] I_in, // Input current
    output logic spike          // Output spike
);

    logic signed [WIDTH-1:0] V_mem;  // Membrane potential
    logic [3:0] refr_count;  // Refractory period counter
    logic in_refractory;  // Flag for refractory state

    always_ff @(posedge clk or posedge rst) begin
        if (rst) begin
            V_mem <= 0;
            spike <= 0;
            refr_count <= 0;
            in_refractory <= 0;
        end else begin
            if (in_refractory) begin
                // Refractory period: hold membrane potential at zero
                if (refr_count == 0) begin
                    in_refractory <= 0; // End refractory period
                end else begin
                    refr_count <= refr_count - 1;
                end
                spike <= 0;
            end else begin
                // Leaky integration
                V_mem <= V_mem + I_in - LEAK_FACTOR;

                // Spike generation if threshold is exceeded
                if (V_mem >= V_THRESHOLD) begin
                    spike <= 1;
                    V_mem <= 0; // Reset potential after spike
                    in_refractory <= 1;
                    refr_count <= REFRACTORY_PERIOD - 1;
                end else begin
                    spike <= 0;
                end
            end
        end
    end
endmodule
`

First issue I addressed that the `refr_count` variable needs to be based off of the `REFRACTORY_PERIOD` width. I prompted it with the following:
"Make sure that the size of the refr_count is based on the width of the REFACTORY_PERIOD"

`module lif_neuron #(
    parameter int WIDTH = 16,           // Bit width of potential and current
    parameter int V_THRESHOLD = 30000,  // Spike threshold
    parameter int LEAK_FACTOR = 100,    // Leakage per clock cycle
    parameter int REFRACTORY_PERIOD = 10 // Number of clock cycles neuron is inactive after spike
) (
    input  logic clk,          // Clock signal
    input  logic rst,          // Reset signal
    input  logic signed [WIDTH-1:0] I_in, // Input current
    output logic spike          // Output spike
);

    logic signed [WIDTH-1:0] V_mem;  // Membrane potential
    localparam int REFRACTORY_WIDTH = $clog2(REFRACTORY_PERIOD + 1); // Ensure enough bits
    logic [REFRACTORY_WIDTH-1:0] refr_count;  // Refractory counter
    logic in_refractory;  // Flag for refractory state

    always_ff @(posedge clk or posedge rst) begin
        if (rst) begin
            V_mem <= 0;
            spike <= 0;
            refr_count <= 0;
            in_refractory <= 0;
        end else begin
            if (in_refractory) begin
                // Refractory period: hold membrane potential at zero
                if (refr_count == 0) begin
                    in_refractory <= 0; // End refractory period
                end else begin
                    refr_count <= refr_count - 1;
                end
                spike <= 0;
            end else begin
                // Leaky integration
                V_mem <= V_mem + I_in - LEAK_FACTOR;

                // Spike generation if threshold is exceeded
                if (V_mem >= V_THRESHOLD) begin
                    spike <= 1;
                    V_mem <= 0; // Reset potential after spike
                    in_refractory <= 1;
                    refr_count <= REFRACTORY_PERIOD - 1;
                end else begin
                    spike <= 0;
                end
            end
        end
    end
endmodule
`
# Week 2 Challenges

## Challenge 6
First thing I did this weeks challenges was to reinforce my understanding of what a perceptron was. So my first question was:

"What is a perceptron?"

ChatGPT gave me a fairly simple breakdown of what a perceptron was and how it worked:
![What is a Perceptron?](https://github.com/user-attachments/assets/62aed565-4a62-4028-be6d-b9d126507172)

I followed this up by asking what a Sigmoid activation function was.

"What is a sigmoid activation function?"

The most useful responses to this for me was the examples and mental images ChatGPT returned. It did give the generalized formula and
what that meant for a perceptron, but the example gave me a mathematical framework along with the mental model for how to grasp what
we talked about in class. This helps as I am a visual learner.
![Example of a sigmoid](https://github.com/user-attachments/assets/f815de67-acad-4a4c-9a6c-49c6d404f95a)
![Mental model of a sigmoid](https://github.com/user-attachments/assets/89a482ce-9a57-4035-893b-c1c9a90aa473)

I then prompted ChatGPT to explain to me how a perceptron with a sigmoid activation function works:

"What would a sigmoid activation function with a perceptron look like?"

This gave me a really good mathematical explanation of how these two work together along with a python script
of a perceptron with a sigmoid activation function.

![Perceptron with sigmoid](https://github.com/user-attachments/assets/84274654-6c3e-4b45-a317-b115eedc7693)

```Python
import numpy as np

def sigmoid(x):
    return 1 / (1 + np.exp(-x))

def perceptron_with_sigmoid(inputs, weights, bias):
    z = np.dot(inputs, weights) + bias
    return sigmoid(z)

# Example
inputs = np.array([0.5, 0.8])
weights = np.array([1.2, -0.9])
bias = 0.1

output = perceptron_with_sigmoid(inputs, weights, bias)
print(f"Output: {output:.4f}")
```

With this explanation I felt comfortable to start the challenge for #6 as I felt I now had all the information I needed to do a training.
I did have ChatGPT do one more graphical visualization for me before moving on, but that can easily be prompted.

![Perceptron with sigmoid visualization](https://github.com/user-attachments/assets/cd76c588-2b9c-44a8-be1d-7fb06a7746d9)

I then asked ChatGPT to implement a perceptron with a sigmoid activation function for me in C.

"Can you implement a simple perceptron with two inputs and sigmoid activation function in C?"

It gave me the following C code as a result.

```C
#include <stdio.h>
#include <math.h>

// Sigmoid activation function
double sigmoid(double x) {
    return 1.0 / (1.0 + exp(-x));
}

// Perceptron with sigmoid activation
double perceptron(double inputs[], double weights[], double bias, int size) {
    double z = 0.0;

    for (int i = 0; i < size; i++) {
        z += inputs[i] * weights[i];
    }
    z += bias;

    return sigmoid(z);
}

int main() {
    // Example inputs
    double inputs[2] = {0.6, 0.9};
    double weights[2] = {1.0, -1.5};
    double bias = 0.2;

    double output = perceptron(inputs, weights, bias, 2);
    printf("Perceptron output: %.4f\n", output);

    return 0;
}
```

I however wanted more capability to tune the perceptron via the command line.

"have the weights, inputs, and bias passed in via the command line. Use getopts() please"

This generated the following code.

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <math.h>

// Sigmoid activation function
double sigmoid(double x) {
    return 1.0 / (1.0 + exp(-x));
}

// Perceptron computation
double perceptron(double inputs[], double weights[], double bias, int size) {
    double z = 0.0;
    for (int i = 0; i < size; i++) {
        z += inputs[i] * weights[i];
    }
    z += bias;
    return sigmoid(z);
}

int main(int argc, char *argv[]) {
    double inputs[2] = {0.0, 0.0};
    double weights[2] = {0.0, 0.0};
    double bias = 0.0;

    int opt;
    while ((opt = getopt(argc, argv, "i:w:b:")) != -1) {
        switch (opt) {
            case 'i': {
                if (sscanf(optarg, "%lf,%lf", &inputs[0], &inputs[1]) != 2) {
                    fprintf(stderr, "Invalid input format. Use -i val1,val2\n");
                    return 1;
                }
                break;
            }
            case 'w': {
                if (sscanf(optarg, "%lf,%lf", &weights[0], &weights[1]) != 2) {
                    fprintf(stderr, "Invalid weight format. Use -w val1,val2\n");
                    return 1;
                }
                break;
            }
            case 'b': {
                bias = atof(optarg);
                break;
            }
            default:
                fprintf(stderr, "Usage: %s -i val1,val2 -w val1,val2 -b bias\n", argv[0]);
                return 1;
        }
    }

    double output = perceptron(inputs, weights, bias, 2);
    printf("Perceptron output: %.4f\n", output);

    return 0;
}
```

ChatGPT did provide some helpful tips on how to run his code.

![Perceptron CLI Usage](https://github.com/user-attachments/assets/054c08e5-3580-4bf1-bebd-4f863407c6d6)

I felt this would not be useful for a new user however, we should have some sort of prompt be able to give the user feedback on how to use
the new CLI tools we added to the code.

"and a help function explaining how to pass in variables inside getopts() please"

This gave the following code:

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <math.h>

void print_help(const char *prog_name) {
    printf("Usage: %s -i val1,val2 -w val1,val2 -b bias\n", prog_name);
    printf("\nOptions:\n");
    printf("  -i  Two comma-separated input values (e.g. -i 0.6,0.9)\n");
    printf("  -w  Two comma-separated weight values (e.g. -w 1.0,-1.5)\n");
    printf("  -b  A single bias value (e.g. -b 0.2)\n");
    printf("  -h  Show this help message\n\n");
    printf("Example:\n");
    printf("  %s -i 0.6,0.9 -w 1.0,-1.5 -b 0.2\n", prog_name);
}

// Sigmoid activation function
double sigmoid(double x) {
    return 1.0 / (1.0 + exp(-x));
}

// Perceptron computation
double perceptron(double inputs[], double weights[], double bias, int size) {
    double z = 0.0;
    for (int i = 0; i < size; i++) {
        z += inputs[i] * weights[i];
    }
    z += bias;
    return sigmoid(z);
}

int main(int argc, char *argv[]) {
    double inputs[2] = {0.0, 0.0};
    double weights[2] = {0.0, 0.0};
    double bias = 0.0;
    int got_input = 0, got_weights = 0, got_bias = 0;

    int opt;
    while ((opt = getopt(argc, argv, "i:w:b:h")) != -1) {
        switch (opt) {
            case 'i':
                if (sscanf(optarg, "%lf,%lf", &inputs[0], &inputs[1]) != 2) {
                    fprintf(stderr, "Invalid input format. Use -i val1,val2\n");
                    return 1;
                }
                got_input = 1;
                break;
            case 'w':
                if (sscanf(optarg, "%lf,%lf", &weights[0], &weights[1]) != 2) {
                    fprintf(stderr, "Invalid weight format. Use -w val1,val2\n");
                    return 1;
                }
                got_weights = 1;
                break;
            case 'b':
                bias = atof(optarg);
                got_bias = 1;
                break;
            case 'h':
                print_help(argv[0]);
                return 0;
            default:
                print_help(argv[0]);
                return 1;
        }
    }

    if (!got_input || !got_weights || !got_bias) {
        fprintf(stderr, "Error: All options -i, -w, and -b are required.\n\n");
        print_help(argv[0]);
        return 1;
    }

    double output = perceptron(inputs, weights, bias, 2);
    printf("Perceptron output: %.4f\n", output);

    return 0;
}
```

Along with this helpful prompt on how to use the new command.

![Perceptron CLI Help Function](https://github.com/user-attachments/assets/3282cadf-7cad-4f7c-8647-9851b20fc335)

This was good but I wanted the code to be more professionally clean prompting the following task for ChatGPT.

"please move the opt parsing into its own function"

Which gave me the final code output for my two input perceptron with a sigmoid activation function.

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <math.h>

void print_help(const char *prog_name) {
    printf("Usage: %s -i val1,val2 -w val1,val2 -b bias\n", prog_name);
    printf("\nOptions:\n");
    printf("  -i  Two comma-separated input values (e.g. -i 0.6,0.9)\n");
    printf("  -w  Two comma-separated weight values (e.g. -w 1.0,-1.5)\n");
    printf("  -b  A single bias value (e.g. -b 0.2)\n");
    printf("  -h  Show this help message\n\n");
    printf("Example:\n");
    printf("  %s -i 0.6,0.9 -w 1.0,-1.5 -b 0.2\n", prog_name);
}

// Sigmoid activation function
double sigmoid(double x) {
    return 1.0 / (1.0 + exp(-x));
}

// Perceptron computation
double perceptron(double inputs[], double weights[], double bias, int size) {
    double z = 0.0;
    for (int i = 0; i < size; i++) {
        z += inputs[i] * weights[i];
    }
    z += bias;
    return sigmoid(z);
}

// Argument parser
int parse_arguments(int argc, char *argv[], double inputs[], double weights[], double *bias) {
    int got_input = 0, got_weights = 0, got_bias = 0;
    int opt;

    while ((opt = getopt(argc, argv, "i:w:b:h")) != -1) {
        switch (opt) {
            case 'i':
                if (sscanf(optarg, "%lf,%lf", &inputs[0], &inputs[1]) != 2) {
                    fprintf(stderr, "Invalid input format. Use -i val1,val2\n");
                    return 1;
                }
                got_input = 1;
                break;
            case 'w':
                if (sscanf(optarg, "%lf,%lf", &weights[0], &weights[1]) != 2) {
                    fprintf(stderr, "Invalid weight format. Use -w val1,val2\n");
                    return 1;
                }
                got_weights = 1;
                break;
            case 'b':
                *bias = atof(optarg);
                got_bias = 1;
                break;
            case 'h':
                print_help(argv[0]);
                exit(0);
            default:
                print_help(argv[0]);
                return 1;
        }
    }

    if (!got_input || !got_weights || !got_bias) {
        fprintf(stderr, "Error: All options -i, -w, and -b are required.\n\n");
        print_help(argv[0]);
        return 1;
    }

    return 0;
}

int main(int argc, char *argv[]) {
    double inputs[2] = {0.0, 0.0};
    double weights[2] = {0.0, 0.0};
    double bias = 0.0;

    if (parse_arguments(argc, argv, inputs, weights, &bias) != 0) {
        return 1;
    }

    double output = perceptron(inputs, weights, bias, 2);
    printf("Perceptron output: %.4f\n", output);

    return 0;
}
```

This is the final usage of the perceptron that was in my code that can be found in the code/ch6 folder. All files will be included at the
end of this weeks challenges.


# Final Project

## Challenge 9 (Final Project Challenge)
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


