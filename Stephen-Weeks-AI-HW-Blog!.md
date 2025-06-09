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

I next needed to understand the training we were supposed to be creating for the NAND and XOR gates for the problems presented to us in this
challenge.

"What is the perceptron learning rule?"

ChatGPT gave some good examples and explanations, but what made the most sense to me was the example and mathematical solution for how weights
and the bias are updated. I tend to do better with formulas, graphs, and examples as a learner. So these are what I honed in on even though
the textual explanations were acceptable.

![Weight and Bias Update](https://github.com/user-attachments/assets/e0153e35-2d00-4879-8794-a9b33ae12896)

![Example](https://github.com/user-attachments/assets/43bba6f0-a3d9-44f5-8add-c9c7300f3858)

I now needed to build this solution for a two input NAND Gate!

"Yes I would like a C implementation of this rule for my perceptron for a NAND gate"

ChatGPT provided me the following code that could be used again in C.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

// Activation function
double sigmoid(double x) {
    return 1.0 / (1.0 + exp(-x));
}

// Derivative of sigmoid for gradient calculation
double sigmoid_derivative(double x) {
    double s = sigmoid(x);
    return s * (1 - s);
}

// Forward pass
double forward(double inputs[], double weights[], double bias) {
    double z = 0.0;
    for (int i = 0; i < 2; i++) {
        z += inputs[i] * weights[i];
    }
    z += bias;
    return sigmoid(z);
}

// Training the perceptron using the Perceptron Learning Rule
void train(double weights[], double *bias, double learning_rate, int epochs) {
    // NAND gate truth table
    double training_inputs[4][2] = {
        {0, 0},
        {0, 1},
        {1, 0},
        {1, 1}
    };
    double labels[4] = {1, 1, 1, 0};

    for (int e = 0; e < epochs; e++) {
        for (int i = 0; i < 4; i++) {
            double *x = training_inputs[i];
            double y = labels[i];

            // Weighted sum
            double z = x[0] * weights[0] + x[1] * weights[1] + *bias;
            double output = sigmoid(z);
            double error = y - output;

            // Gradient descent update
            double delta = error * sigmoid_derivative(z);
            for (int j = 0; j < 2; j++) {
                weights[j] += learning_rate * delta * x[j];
            }
            *bias += learning_rate * delta;
        }
    }
}

int main() {
    double weights[2] = {0.0, 0.0};
    double bias = 0.0;
    double learning_rate = 0.1;
    int epochs = 10000;

    train(weights, &bias, learning_rate, epochs);

    printf("Trained weights: w1=%.4f, w2=%.4f\n", weights[0], weights[1]);
    printf("Trained bias: %.4f\n\n", bias);

    // Test the trained perceptron on NAND inputs
    int inputs[4][2] = {{0, 0}, {0, 1}, {1, 0}, {1, 1}};
    for (int i = 0; i < 4; i++) {
        double in[2] = {inputs[i][0], inputs[i][1]};
        double out = forward(in, weights, bias);
        printf("Input: %d %d -> Output: %.4f (rounded: %d)\n",
               inputs[i][0], inputs[i][1], out, out >= 0.5 ? 1 : 0);
    }

    return 0;
}
```

It also gave me example output of what the training would look like.

```yaml
Trained weights: w1=-5.3964, w2=-5.3964
Trained bias: 8.0533

Input: 0 0 -> Output: 0.9997 (rounded: 1)
Input: 0 1 -> Output: 0.9938 (rounded: 1)
Input: 1 0 -> Output: 0.9938 (rounded: 1)
Input: 1 1 -> Output: 0.0190 (rounded: 0)
```

We notice in the code segment that it gave us that our epoch was 10k runs. This is in fact way more than what is needed to train the
neuron layer. I did not correct ChatGPT because (1) I am still new to this and uncertain of where I should focus on changes and (2)
I wanted to keep the experiment of vibe coding going, where I look for, run, and correct ChatGPT coding standards. Again this is the C
code that I used.

I wanted to push this farther though, I wanted to try training for a generalized NAND gate of N inputs, not just that for a 2 input NAND
gate. Here is my prompt to get training for that.

"can we re-write this test for a generalized binary NAND function?"

First ChatGPT explained to me the gate explanation for how it would do that generalized gate training.

![Generalized NAND Training](https://github.com/user-attachments/assets/04845f90-1502-4374-b55c-544491ac8d85)

We see that instead of using the LUT that it did in the other C-code, it would train using C primitives, such that bitwise ANDs that are NOTed
are equivalent to NAND (since C does not have a NAND primitive unless you do `~&`). This is important because we will not have the luxury of a
LUT since we do not know the size of the input that the user is going to give us.

Here is the code and example output that was provided by ChatGPT

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

// Sigmoid and its derivative
double sigmoid(double x) {
    return 1.0 / (1.0 + exp(-x));
}

double sigmoid_derivative(double x) {
    double s = sigmoid(x);
    return s * (1 - s);
}

// Evaluate NAND truth table for N binary inputs
int nand_target(int *inputs, int size) {
    int and_result = 1;
    for (int i = 0; i < size; i++) {
        and_result &= inputs[i];
    }
    return !and_result;
}

// Generate all binary combinations for N inputs
void generate_inputs(int **data, int n_inputs, int n_samples) {
    for (int i = 0; i < n_samples; i++) {
        for (int j = 0; j < n_inputs; j++) {
            data[i][j] = (i >> (n_inputs - j - 1)) & 1;
        }
    }
}

// Forward pass
double forward(int *inputs, double *weights, double bias, int size) {
    double z = 0.0;
    for (int i = 0; i < size; i++) {
        z += inputs[i] * weights[i];
    }
    z += bias;
    return sigmoid(z);
}

// Training
void train(double *weights, double *bias, int n_inputs, double lr, int epochs) {
    int n_samples = 1 << n_inputs;

    // Allocate training data
    int **train_data = malloc(n_samples * sizeof(int *));
    for (int i = 0; i < n_samples; i++) {
        train_data[i] = malloc(n_inputs * sizeof(int));
    }

    generate_inputs(train_data, n_inputs, n_samples);

    for (int e = 0; e < epochs; e++) {
        for (int i = 0; i < n_samples; i++) {
            int *x = train_data[i];
            int y = nand_target(x, n_inputs);

            double z = 0.0;
            for (int j = 0; j < n_inputs; j++) {
                z += weights[j] * x[j];
            }
            z += *bias;

            double output = sigmoid(z);
            double error = y - output;
            double delta = error * sigmoid_derivative(z);

            for (int j = 0; j < n_inputs; j++) {
                weights[j] += lr * delta * x[j];
            }
            *bias += lr * delta;
        }
    }

    // Free data
    for (int i = 0; i < n_samples; i++) free(train_data[i]);
    free(train_data);
}

int main() {
    int n_inputs = 3;
    int n_samples = 1 << n_inputs; // 2^n_inputs
    double lr = 0.1;
    int epochs = 10000;

    double *weights = calloc(n_inputs, sizeof(double));
    double bias = 0.0;

    train(weights, &bias, n_inputs, lr, epochs);

    printf("Trained weights and bias:\n");
    for (int i = 0; i < n_inputs; i++) {
        printf("w[%d] = %.4f\n", i, weights[i]);
    }
    printf("bias = %.4f\n\n", bias);

    printf("Testing NAND gate with %d inputs:\n", n_inputs);
    for (int i = 0; i < n_samples; i++) {
        int inputs[n_inputs];
        for (int j = 0; j < n_inputs; j++) {
            inputs[j] = (i >> (n_inputs - j - 1)) & 1;
        }

        double out = forward(inputs, weights, bias, n_inputs);
        int predicted = out >= 0.5 ? 1 : 0;

        printf("Input: ");
        for (int j = 0; j < n_inputs; j++) {
            printf("%d ", inputs[j]);
        }
        printf("-> Output: %.4f (rounded: %d)\n", out, predicted);
    }

    free(weights);
    return 0;
}
```

```yaml
Trained weights and bias:
w[0] = -4.9864
w[1] = -4.9864
w[2] = -4.9864
bias = 7.4804

Testing NAND gate with 3 inputs:
Input: 0 0 0 -> Output: 0.9994 (rounded: 1)
Input: 0 0 1 -> Output: 0.9992 (rounded: 1)
Input: 0 1 0 -> Output: 0.9992 (rounded: 1)
Input: 0 1 1 -> Output: 0.9988 (rounded: 1)
Input: 1 0 0 -> Output: 0.9992 (rounded: 1)
Input: 1 0 1 -> Output: 0.9988 (rounded: 1)
Input: 1 1 0 -> Output: 0.9988 (rounded: 1)
Input: 1 1 1 -> Output: 0.0125 (rounded: 0)
```
A person with a clever eye will notice that this does not give me C code that allows the user to prompt the inputs to the gate. ChatGPT
noticed this and asked if I would like to adjust this before needing to be prompted. I answered yes and it provided this code.

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <math.h>

// Sigmoid and its derivative
double sigmoid(double x) {
    return 1.0 / (1.0 + exp(-x));
}

double sigmoid_derivative(double x) {
    double s = sigmoid(x);
    return s * (1 - s);
}

// NAND target function
int nand_target(int *inputs, int size) {
    int and_result = 1;
    for (int i = 0; i < size; i++) {
        and_result &= inputs[i];
    }
    return !and_result;
}

// Generate binary input combinations
void generate_inputs(int **data, int n_inputs, int n_samples) {
    for (int i = 0; i < n_samples; i++) {
        for (int j = 0; j < n_inputs; j++) {
            data[i][j] = (i >> (n_inputs - j - 1)) & 1;
        }
    }
}

// Forward pass
double forward(int *inputs, double *weights, double bias, int size) {
    double z = 0.0;
    for (int i = 0; i < size; i++) {
        z += inputs[i] * weights[i];
    }
    z += bias;
    return sigmoid(z);
}

// Training function
void train(double *weights, double *bias, int n_inputs, double lr, int epochs) {
    int n_samples = 1 << n_inputs;

    int **train_data = malloc(n_samples * sizeof(int *));
    for (int i = 0; i < n_samples; i++) {
        train_data[i] = malloc(n_inputs * sizeof(int));
    }

    generate_inputs(train_data, n_inputs, n_samples);

    for (int e = 0; e < epochs; e++) {
        for (int i = 0; i < n_samples; i++) {
            int *x = train_data[i];
            int y = nand_target(x, n_inputs);

            double z = 0.0;
            for (int j = 0; j < n_inputs; j++) {
                z += weights[j] * x[j];
            }
            z += *bias;

            double output = sigmoid(z);
            double error = y - output;
            double delta = error * sigmoid_derivative(z);

            for (int j = 0; j < n_inputs; j++) {
                weights[j] += lr * delta * x[j];
            }
            *bias += lr * delta;
        }
    }

    for (int i = 0; i < n_samples; i++) free(train_data[i]);
    free(train_data);
}

// Help menu
void print_help(const char *prog_name) {
    printf("Usage: %s -n num_inputs\n", prog_name);
    printf("\nOptions:\n");
    printf("  -n  Number of binary inputs (e.g. -n 3)\n");
    printf("  -h  Show this help message\n\n");
    printf("Example:\n");
    printf("  %s -n 3\n", prog_name);
}

int main(int argc, char *argv[]) {
    int n_inputs = 0;
    int opt;

    while ((opt = getopt(argc, argv, "n:h")) != -1) {
        switch (opt) {
            case 'n':
                n_inputs = atoi(optarg);
                break;
            case 'h':
                print_help(argv[0]);
                return 0;
            default:
                print_help(argv[0]);
                return 1;
        }
    }

    if (n_inputs <= 0) {
        fprintf(stderr, "Error: You must specify -n with a positive number of inputs.\n\n");
        print_help(argv[0]);
        return 1;
    }

    int n_samples = 1 << n_inputs;
    double lr = 0.1;
    int epochs = 10000;
    double *weights = calloc(n_inputs, sizeof(double));
    double bias = 0.0;

    train(weights, &bias, n_inputs, lr, epochs);

    printf("Trained weights and bias:\n");
    for (int i = 0; i < n_inputs; i++) {
        printf("w[%d] = %.4f\n", i, weights[i]);
    }
    printf("bias = %.4f\n\n", bias);

    printf("Testing NAND gate with %d inputs:\n", n_inputs);
    for (int i = 0; i < n_samples; i++) {
        int inputs[n_inputs];
        for (int j = 0; j < n_inputs; j++) {
            inputs[j] = (i >> (n_inputs - j - 1)) & 1;
        }

        double out = forward(inputs, weights, bias, n_inputs);
        int predicted = out >= 0.5 ? 1 : 0;

        printf("Input: ");
        for (int j = 0; j < n_inputs; j++) {
            printf("%d ", inputs[j]);
        }
        printf("-> Output: %.4f (rounded: %d)\n", out, predicted);
    }

    free(weights);
    return 0;
}
```

```yaml
Trained weights and bias:
w[0] = -4.93
w[1] = -4.93
w[2] = -4.93
bias = 7.39

Testing NAND gate with 3 inputs:
Input: 0 0 0 -> Output: 0.9994 (rounded: 1)
...
Input: 1 1 1 -> Output: 0.0150 (rounded: 0)
```

This was the C code I wanted to use for my generalized NAND gate for N inputs. I ported it to this GitHub repo and it worked! Only for up
to an input of 5! This is nice, but not at all what I wanted for my code. I want to be able to make any NAND gate fan-in (At least to 64
lines). I explained this to ChatGPT.

"Our general NAND training code fails for values of n >= 6"

Here are the reasoning and solutions that ChatGPT gave me.

![Ch6_Reason1](https://github.com/user-attachments/assets/4808ab1b-3996-4cf5-a787-3eba07c53836)
![Ch6_Reason2](https://github.com/user-attachments/assets/c80ab4b3-0f10-4c0c-8c9a-02e1b1ec2d1b)
![Ch6_Reason3](https://github.com/user-attachments/assets/6910c60b-cf2e-4da6-abb3-11474ee4a31a)

So lets do this!

"please re-write the code to handle n >= 6 robustly"

It gave me this C code that I used

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <math.h>
#include <time.h>

// Sigmoid and its derivative
double sigmoid(double x) {
    return 1.0 / (1.0 + exp(-x));
}

double sigmoid_derivative(double x) {
    double s = sigmoid(x);
    return s * (1 - s);
}

// NAND target function
int nand_target(int *inputs, int size) {
    int and_result = 1;
    for (int i = 0; i < size; i++) {
        and_result &= inputs[i];
    }
    return !and_result;
}

// Generate binary input combinations
void generate_inputs(int **data, int n_inputs, int n_samples) {
    for (int i = 0; i < n_samples; i++) {
        for (int j = 0; j < n_inputs; j++) {
            data[i][j] = (i >> (n_inputs - j - 1)) & 1;
        }
    }
}

// Forward pass
double forward(int *inputs, double *weights, double bias, int size) {
    double z = 0.0;
    for (int i = 0; i < size; i++) {
        z += inputs[i] * weights[i];
    }
    z += bias;
    return sigmoid(z);
}

// Training function
void train(double *weights, double *bias, int n_inputs, double lr, int epochs) {
    int n_samples = 1 << n_inputs;

    int **train_data = malloc(n_samples * sizeof(int *));
    for (int i = 0; i < n_samples; i++) {
        train_data[i] = malloc(n_inputs * sizeof(int));
    }

    generate_inputs(train_data, n_inputs, n_samples);

    for (int e = 0; e < epochs; e++) {
        for (int i = 0; i < n_samples; i++) {
            int *x = train_data[i];
            int y = nand_target(x, n_inputs);

            double z = 0.0;
            for (int j = 0; j < n_inputs; j++) {
                z += weights[j] * x[j];
            }
            z += *bias;

            double output = sigmoid(z);
            double error = y - output;
            double delta = error * sigmoid_derivative(z);

            for (int j = 0; j < n_inputs; j++) {
                weights[j] += lr * delta * x[j];
            }
            *bias += lr * delta;
        }
    }

    for (int i = 0; i < n_samples; i++) free(train_data[i]);
    free(train_data);
}

// Help menu
void print_help(const char *prog_name) {
    printf("Usage: %s -n num_inputs\n", prog_name);
    printf("\nOptions:\n");
    printf("  -n  Number of binary inputs (e.g. -n 6)\n");
    printf("  -h  Show this help message\n\n");
    printf("Example:\n");
    printf("  %s -n 6\n", prog_name);
}

int main(int argc, char *argv[]) {
    int n_inputs = 0;
    int opt;

    while ((opt = getopt(argc, argv, "n:h")) != -1) {
        switch (opt) {
            case 'n':
                n_inputs = atoi(optarg);
                break;
            case 'h':
                print_help(argv[0]);
                return 0;
            default:
                print_help(argv[0]);
                return 1;
        }
    }

    if (n_inputs <= 0) {
        fprintf(stderr, "Error: You must specify -n with a positive number of inputs.\n\n");
        print_help(argv[0]);
        return 1;
    }

    int n_samples = 1 << n_inputs;
    double *weights = malloc(n_inputs * sizeof(double));
    double bias = n_inputs * 1.0; // Start with a bias large enough to oppose input sum
    double lr = (n_inputs >= 6) ? 0.5 : 0.1;
    int epochs = (n_inputs >= 6) ? 50000 : 10000;

    // Initialize weights with small negative values
    for (int i = 0; i < n_inputs; i++) {
        weights[i] = -0.5;
    }

    train(weights, &bias, n_inputs, lr, epochs);

    printf("Trained weights and bias:\n");
    for (int i = 0; i < n_inputs; i++) {
        printf("w[%d] = %.4f\n", i, weights[i]);
    }
    printf("bias = %.4f\n\n", bias);

    printf("Testing NAND gate with %d inputs:\n", n_inputs);
    for (int i = 0; i < n_samples; i++) {
        int inputs[n_inputs];
        for (int j = 0; j < n_inputs; j++) {
            inputs[j] = (i >> (n_inputs - j - 1)) & 1;
        }

        double out = forward(inputs, weights, bias, n_inputs);
        int predicted = out >= 0.5 ? 1 : 0;

        printf("Input: ");
        for (int j = 0; j < n_inputs; j++) {
            printf("%d ", inputs[j]);
        }
        printf("-> Output: %.4f (rounded: %d)\n", out, predicted);
    }

    free(weights);
    return 0;
}
```

This gave me expected results up to 16 inputs! I did not try anything larger than this because 16 inputs training took an hour and I doubt
with my single core i7 will be able to do sufficient compile time to handle this training.

We did NAND! Lets do a simple 2-input XOR gate now too!

"Okay, lets now use the perceptron learning rule to write a training algorithm for a 2-input XOR gate"

Uh-oh! Here is the XOR problem that was discussed in class!

![Single Layer Perceptron XOR Issue](https://github.com/user-attachments/assets/5c6630a4-9687-4992-954f-d77fda1878a1)

As we see in this simple explanation, we cannot use a single layer for a perceptron to train for XOR as it can only draw one linear solution
space, and there is no way to separate the needed solution space with a single line. It even suggests I use an MLP (multi layer perceptron) network
to solve this problem! So of course I prompt it to do so, but that is for challenge 8!

Before we finish Challenge 6, let us see if it can give us a bit more of an explanation of why the XOR problem is a problem for a single layer
perceptron network.

"Returning before, why can't we solve the XOR problem with one layer of perceptron's? Please explain in detail with graphs and math."

Again, I learn best either through visuals or mathematical language. So I asked ChatGPT to give these for me! It first gave me a plain text simple
rendering of the solution space. This visualization, while primitive, helps show that there is no way one line can have the acceptance rate on one
side and the rejection rates on the other.

```plaintext
      x₂
       ↑
   1.0 ┤  ❌      ✅
       │
   0.5 ┤
       │
   0.0 ┤  ❌      ✅
       └────────────→ x₁
           0.0     1.0
```

ChatGPT failed on giving me a sufficient mathematical representation, merely just re-iterating the perceptron equation and how it worked to create
its solution space. I did prompt it to give a more exact visualization of the perceptron and it gave me this.

![XOR SLP visualization](https://github.com/user-attachments/assets/693c5a88-19a3-4306-97cf-d02e41f7c251)

This concludes the working blog and space for challenge 6! Onto Challenge 7 for this weeks work.

## Challenge 7

## Challenge 8

For challenge 8 I was able to continue my prompt from Challenge 6. We cannot solve the XOR problem because of the line problem we discussed
in challenge 6. ChatGPT, knowing I could not solve this problem, instead prompted me to use a multi-layered perceptron MLP to solve this problem.
I didn't even need to ask for the specific one given in the challenge, but merely asked it to give me a minimal MLP that solves the XOR
problem for a 2-bit XOR gate.

"Let us do a Minimal XOR-only hardcoded MLP"

ChatGPT explained that a minimal MLP for an XOR training would have 2 input neurons, 2 hidden neurons, and 1 output neuron. These would then
use backpropagation and feed-forward to solve this problem. It then gave me the following C code.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>
#include <time.h>

#define LEARNING_RATE 0.5
#define EPOCHS 10000

// Sigmoid + derivative
double sigmoid(double x) {
    return 1.0 / (1.0 + exp(-x));
}

double sigmoid_derivative(double x) {
    double s = sigmoid(x);
    return s * (1 - s);
}

// XOR data
double inputs[4][2] = {
    {0, 0},
    {0, 1},
    {1, 0},
    {1, 1}
};

double targets[4] = {0, 1, 1, 0};

int main() {
    srand(time(NULL));

    // Weights and biases
    double w_input_hidden[2][2];  // 2 inputs → 2 hidden
    double b_hidden[2];
    double w_hidden_output[2];    // 2 hidden → 1 output
    double b_output;

    // Random initialization [-1, 1]
    for (int i = 0; i < 2; i++) {
        b_hidden[i] = ((double)rand() / RAND_MAX) * 2 - 1;
        w_hidden_output[i] = ((double)rand() / RAND_MAX) * 2 - 1;
        for (int j = 0; j < 2; j++) {
            w_input_hidden[i][j] = ((double)rand() / RAND_MAX) * 2 - 1;
        }
    }
    b_output = ((double)rand() / RAND_MAX) * 2 - 1;

    // Training
    for (int epoch = 0; epoch < EPOCHS; epoch++) {
        for (int sample = 0; sample < 4; sample++) {
            double x1 = inputs[sample][0];
            double x2 = inputs[sample][1];
            double y = targets[sample];

            // Forward pass
            double h_in[2], h_out[2];
            for (int i = 0; i < 2; i++) {
                h_in[i] = x1 * w_input_hidden[0][i] + x2 * w_input_hidden[1][i] + b_hidden[i];
                h_out[i] = sigmoid(h_in[i]);
            }

            double z = h_out[0] * w_hidden_output[0] + h_out[1] * w_hidden_output[1] + b_output;
            double output = sigmoid(z);

            // Backpropagation
            double error = y - output;
            double d_output = error * sigmoid_derivative(z);

            double d_hidden[2];
            for (int i = 0; i < 2; i++) {
                d_hidden[i] = d_output * w_hidden_output[i] * sigmoid_derivative(h_in[i]);
            }

            // Update output weights and bias
            for (int i = 0; i < 2; i++) {
                w_hidden_output[i] += LEARNING_RATE * d_output * h_out[i];
            }
            b_output += LEARNING_RATE * d_output;

            // Update input→hidden weights and biases
            for (int i = 0; i < 2; i++) {
                w_input_hidden[0][i] += LEARNING_RATE * d_hidden[i] * x1;
                w_input_hidden[1][i] += LEARNING_RATE * d_hidden[i] * x2;
                b_hidden[i] += LEARNING_RATE * d_hidden[i];
            }
        }
    }

    // Test the network
    printf("XOR learned:\n");
    for (int i = 0; i < 4; i++) {
        double x1 = inputs[i][0];
        double x2 = inputs[i][1];

        double h_out[2];
        for (int j = 0; j < 2; j++) {
            double h_in = x1 * w_input_hidden[0][j] + x2 * w_input_hidden[1][j] + b_hidden[j];
            h_out[j] = sigmoid(h_in);
        }

        double z = h_out[0] * w_hidden_output[0] + h_out[1] * w_hidden_output[1] + b_output;
        double out = sigmoid(z);

        printf("Input: %.0f %.0f -> Output: %.4f (rounded: %d)\n",
               x1, x2, out, out >= 0.5 ? 1 : 0);
    }

    return 0;
}
```

I ran this and the training results were correct as expected! Giving me the output that ChatGPT suggested.

```yaml
XOR learned:
Input: 0 0 -> Output: 0.0123 (rounded: 0)
Input: 0 1 -> Output: 0.9817 (rounded: 1)
Input: 1 0 -> Output: 0.9812 (rounded: 1)
Input: 1 1 -> Output: 0.0248 (rounded: 0)
```
So we can see that solving the XOR problem can be done with a simple MLP as we discussed in our class lecture.

# Week 3 Challenge

## Challenge 10

There were two ways I could approach the problem this week, I could feed it the code from the repo or ask it to look at the repo itself and
do its best to interpret the code. I chose the latter for two reasons: (1) I wanted to see the limitations of ChatGPT without direct guidance
from myself and (2) test my prompt skills as I feel these sort of questions will become increasingly more important the deeper and more
complex my NeRF project becomes.

So I started off with a simple question for ChatGPT:

"Can you see this repo: https://github.com/ronanmmurphy/Q-Learning-Algorithm? What does it do?"

ChatGPT did a really good job of scanning the code and giving me examples of each of the main description points. As would be expected it
went through the Q-learning algorithm and how it was trying to solve the frozen lake problem. It touched on key components (agent and state),
the Q algorithm and each of its parts: specifically the function `Q(s, a) ← (1 - α) * Q(s, a) + α * (reward + γ * max Q(s', a'))` and a nice
summary on the total synthesis of this explanation. Below is a snippet of the output.

![Q-learning explanation](https://github.com/user-attachments/assets/1170f6f9-6a11-46de-acd0-1d9159d8af36)

Now that I had this explanation I requested that ChatGPT to find me computational bottlenecks (without giving it the python directly).

"Now find me computational bottlenecks in this code. Explain why they are bottlenecks and how you got to them please"

Here I ran into a real limitation of ChatGPT. Below is the full response, but to sum it up: ChatGPT doesn't seem capable of checking out
a public repo and executing code locally. This could be a software security limitation to avoid running dangerous code or just a limitation
of the module. Because I know you can feed code into the LLM, I assume it is more that latter than the former.

"Looks like I ran into an issue trying to directly fetch the raw code file from GitHub—I'm only able to click through URLs that you provide, and that one wasn't accessible in that way."

It did however analyze the code by scanning the repo. Here are the bottlenecks it gave with a quick overview:

(1) Agent.train() loop --> insufficient use of the state class. It did point out at 10k epochs its not a huge deal but is inefficient and
could become a problem for larger grid models than 5x5.

(2) Q-table lookup --> double hash lookup is a major issue for memory lookups, leading to memory bottlenecks. I was surprised it could analyze
for memory issues and not just speed issues.

(3) Random action selection for Epsilon-Greedy Policy --> the main crux here is the slowness comes from calling it multiple times in a loop. This
time could add up to inefficiencies.

(4) Display bottleneck --> this is unimportant to the problem at hand (I should have asked it to only look at the algorithm)

(5) Iterate over end state conditions --> This takes O(n) time to search, a set list or dictionary would be O(1) time and can be specified to the
search space size (ignoring generalization for its suggested approach).

While this information is very interesting, I was disappointed by the lack of explanation and detailed references it gave from the first prompt.
So I followed up with:

"Can you re-do above but this time give the line numbers where you found the bottlenecks?"

I did this because I wanted clear specific examples as I had read the code myself and compiled a different list (mine was: (1) Q computation,
(2) Q table lookup, (3) state updates). This led to a more satisfactory result but ChatGPT did fail to give the correct line numbers. But it was
close enough in the ball park I could see what code it "thought" it was seeing.

![Line Number Specified Bottlenecks](https://github.com/user-attachments/assets/b29231ec-ddc5-451c-97c9-b513cd1f967c)
  

We have a list of bottlenecks, but what are the biggest issues?

"What do you think are the biggest bottlenecks of those you identified? Ignore the visualization issues"

This time I told it to ignore the visualization issue as we do not need to accelerate that! Below are the screen grabs of the top two results along
with the summary it provided.

![Q Issue 1](https://github.com/user-attachments/assets/deb587ed-db72-4b43-afc6-e302b74917a2)

![Q Issue 2](https://github.com/user-attachments/assets/766ad512-83dd-4787-b3ef-6745e7fb6b5d)

![Q Issue Summary](https://github.com/user-attachments/assets/ecb74f87-3f89-49f0-b9ce-eab76ce3a020)

Okay, we have the two major issues we want to solve. How can we solve these in hardware?

"Okay, can you propose a hardware implementation for the two biggest bottlenecks?"

For the Q-table issue ChatGPT suggested we design an SRAM-backed Q-table array. So a memory LUT (similar to the paper!). For the issue
of the constant state update, we could simplify by having the state be a finite state machine (FSM) with reward logic baked into a LUT.
It even gave me an idea of how to use this accelerator on an FPGA without prompting! But we will ignore that for now and just focus on
the HW SystemVerilog design.

"Please write me SystemVerilog for these two hardware implementations. Treat them as two separate files please so I can parse them more easily but that is my only requirement."

I am giving complete free reign to ChatGPT to design these modules, I just wanted them to be easily readable for me. And to my surprise it
did the Q-table lookup correct out of the gate!

```sv
// Q-Table Hardware: SRAM-Based Implementation for 25 states × 4 actions
// Fixed-point 16-bit Q-values, dual-port SRAM for simultaneous read/write

module QTable #(parameter STATE_BITS = 5, // log2(25) = 5
                parameter ACTION_BITS = 2, // log2(4) = 2
                parameter Q_WIDTH = 16)(
    input logic clk,
    input logic rst,

    // Read interface
    input logic [STATE_BITS-1:0] read_state,
    input logic [ACTION_BITS-1:0] read_action,
    output logic [Q_WIDTH-1:0] q_read_data,

    // Write interface
    input logic we, // write enable
    input logic [STATE_BITS-1:0] write_state,
    input logic [ACTION_BITS-1:0] write_action,
    input logic [Q_WIDTH-1:0] q_write_data
);

    // 25 states x 4 actions
    localparam ENTRY_COUNT = 25 * 4;
    logic [Q_WIDTH-1:0] q_table [0:ENTRY_COUNT-1];

    logic [6:0] read_addr, write_addr;
    assign read_addr  = {read_state, read_action};
    assign write_addr = {write_state, write_action};

    // Read
    assign q_read_data = q_table[read_addr];

    // Write
    always_ff @(posedge clk) begin
        if (we) begin
            q_table[write_addr] <= q_write_data;
        end
    end

endmodule
```

However, the FSM had a serious issue: implied latches! Not only was there not a `default:` case (since it is not using unique_case)
but there is not an else to the ifs! (It could also solve this by always doing the latch assignment before the case). So let us have
it fix these issues.

"State Fsm Sv has implicit latches in the case statement, make sure that we have an else with each case"

It did fix the latch! The `default` latch to be specific. But it did not fix the if-else latches. So lets push it a little harder
to give us correct SystemVerilog.

"In State Fsm Sv there also needs to be an else for each if"

And it did it! 👍 

```sv
// State Tracker FSM for 5x5 Grid (FrozenLake environment)
// Handles (x, y) position, obstacle detection, and reset logic

module StateFSM #(parameter X_BITS = 3,  // log2(5) = 3
                   parameter Y_BITS = 3)(
    input logic clk,
    input logic rst,
    input logic [1:0] action,  // 2-bit input: 00=up, 01=down, 10=left, 11=right
    input logic step,         // step trigger (advance 1 time step)

    output logic [X_BITS-1:0] pos_x,
    output logic [Y_BITS-1:0] pos_y,
    output logic is_hole,
    output logic is_goal
);

    // Internal position registers
    logic [X_BITS-1:0] x;
    logic [Y_BITS-1:0] y;

    // Hole ROM: hardcoded 4 positions
    function logic is_hole_pos(input logic [2:0] x_in, input logic [2:0] y_in);
        return (x_in == 1 && y_in == 0) ||
               (x_in == 3 && y_in == 1) ||
               (x_in == 4 && y_in == 2) ||
               (x_in == 1 && y_in == 3);
    endfunction

    function logic is_goal_pos(input logic [2:0] x_in, input logic [2:0] y_in);
        return (x_in == 4 && y_in == 4);
    endfunction

    // Position update
    always_ff @(posedge clk or posedge rst) begin
        if (rst) begin
            x <= 0;
            y <= 0;
        end else if (step) begin
            case (action)
                2'b00: begin
                    if (y > 0) y <= y - 1;
                    else y <= y;
                end
                2'b01: begin
                    if (y < 4) y <= y + 1;
                    else y <= y;
                end
                2'b10: begin
                    if (x > 0) x <= x - 1;
                    else x <= x;
                end
                2'b11: begin
                    if (x < 4) x <= x + 1;
                    else x <= x;
                end
                default: begin
                    x <= x;
                    y <= y;
                end
            endcase
        end
    end

    assign pos_x = x;
    assign pos_y = y;
    assign is_hole = is_hole_pos(x, y);
    assign is_goal = is_goal_pos(x, y);

endmodule
```

We now have an FSM to fix the state issue.

Overall how did ChatGPT do? Not great. It correctly identified and understood the algorithm, but I think its analysis
of the bottleneck and its ordering was a bit weak. While I agree with the Q-table and state issues, I do think ignoring
the computational overhead of the Q-alg calculation was huge! And because it couldn't checkout the code, it couldn't run
any internal profilers. This is bad, so clearly make sure you feed code to ChatGPT before asking it to analyze code.

[Challenge 10 Transcript](https://github.com/sweeksBigBlue/AI_Hardware/blob/main/doc/transcripts/Q_Learning_Hardware_Transcript.pdf)

# Week 4 Challenges

## Challenge 13
For this challenge we were modifying saxpy code that was given in this [CUDA link](https://developer.nvidia.com/blog/easy-introduction-cuda-c-and-c).
We were asked to develop beyond that to be able to modify code to view N runs with detailed explanation and information on what we were seeing. I started 
by trying to get the system to run in Google Collab. This failed spectacularly so I switched to a 2080 GPU processor I have at work. While at first
I tried ChatGPT to help me download the CUDA Tools for 24.04 but found Reddit more useful for that (I will not worry about posting a link here as that
can be easily found on the internet).

Once that was all done I ran using the `nvcc -o saxpy saxpy.cu` command, but was seeing weird results. My errors were showing a 2.0 with timing being incorrect. So I asked ChatGPT about this while providing a screenshot for the errors that I was seeing. CUDA offered to add profiling for the code I had
that was running between N=[16,30). I told it to add that profiling for me, here is the profiling code it provided.

```c++
#include <stdio.h>
#include <math.h>  // for fabsf()

__global__ void saxpy(int n, float a, float *x, float *y) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n)
        y[i] = a * x[i] + y[i];
}

int main(void) {
    // Sweep N from 2^16 to 2^30
    for (int exp = 16; exp <= 30; exp++) {
        unsigned long long N = 1ULL << exp;
        float *x = nullptr, *y = nullptr, *d_x = nullptr, *d_y = nullptr;
        
        // Allocate host memory
        x = (float *)malloc(N * sizeof(float));
        y = (float *)malloc(N * sizeof(float));
        
        if (x == nullptr || y == nullptr) {
            printf("Skipping N = 2^%d (%llu elements): Host malloc failed (too large)\n", exp, N);
            continue;
        }

        // Allocate device memory
        if (cudaMalloc(&d_x, N * sizeof(float)) != cudaSuccess ||
            cudaMalloc(&d_y, N * sizeof(float)) != cudaSuccess) {
            printf("Skipping N = 2^%d (%llu elements): Device cudaMalloc failed (too large)\n", exp, N);
            free(x);
            free(y);
            continue;
        }

        // Initialize x and y arrays
        for (unsigned long long i = 0; i < N; i++) {
            x[i] = 1.0f;
            y[i] = 2.0f;
        }
        
        cudaMemcpy(d_x, x, N * sizeof(float), cudaMemcpyHostToDevice);
        cudaMemcpy(d_y, y, N * sizeof(float), cudaMemcpyHostToDevice);

        // Create CUDA events for timing
        cudaEvent_t start, stop;
        cudaEventCreate(&start);
        cudaEventCreate(&stop);

        // Record start event
        cudaEventRecord(start);

        // Launch kernel
        int threadsPerBlock = 256;
        int blocksPerGrid = (N + threadsPerBlock - 1) / threadsPerBlock;
        saxpy<<<blocksPerGrid, threadsPerBlock>>>(N, 2.0f, d_x, d_y);

        // Synchronize to make sure kernel actually finishes
        cudaError_t errSync  = cudaDeviceSynchronize();
        cudaError_t errAsync = cudaGetLastError();
        if (errSync != cudaSuccess) {
            printf("Sync kernel error at N=2^%d: %s\n", exp, cudaGetErrorString(errSync));
        }
        if (errAsync != cudaSuccess) {
            printf("Async kernel error at N=2^%d: %s\n", exp, cudaGetErrorString(errAsync));
        }

        // Record stop event
        cudaEventRecord(stop);
        cudaEventSynchronize(stop);

        // Calculate elapsed time
        float milliseconds = 0;
        cudaEventElapsedTime(&milliseconds, start, stop);

        // Copy result back to host
        cudaMemcpy(y, d_y, N * sizeof(float), cudaMemcpyDeviceToHost);

        // Compute maximum error
        float maxError = 0.0f;
        for (unsigned long long i = 0; i < N; i++) {
            maxError = fmaxf(maxError, fabsf(y[i] - 4.0f));
        }

        // Output results
        printf("N = 2^%d (%llu elements): Execution time = %.3f ms, Max error = %f\n",
               exp, N, milliseconds, maxError);

        // Clean up
        cudaEventDestroy(start);
        cudaEventDestroy(stop);
        cudaFree(d_x);
        cudaFree(d_y);
        free(x);
        free(y);
    }

    return 0;
}
```

This helped give the following error:
"Async kernel error at N=2^19: the provided PTX was compiled with an unsupported toolchain."

Which meant I wasn't using the right tool chain. My tools were to advanced for my GPU (easy to do in Linux I discovered). ChatGPT
explained that I could assign the architecture in my run command, and that in Linux I could find out my GPU information by running
`nvidia-smi`.

This gave me the following screenshot:
![GPU Info](https://github.com/user-attachments/assets/5f4681d1-2fbf-421b-b8b3-b5b0f3504f94)

That I was able to feed into ChatGPT for it to give me the arch that I needed, which turned out to be sm_75. Thanks to that I could
re-run my command `nvcc -arch=sm_75 -o saxpy saxpy.cu` and got correct good results!

![GPU saxpy results](https://github.com/sweeksBigBlue/AI_Hardware/blob/main/code/week4/ch13/Saxpy_code.png)

Now that I had the result I wanted, ChatGPT asked if I would like to log information and timing in a bar graph, and I suggested this
would be a great result!

```c++
#include <stdio.h>
#include <math.h>
#include <fstream>

__global__ void saxpy(int n, float a, float *x, float *y) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n)
        y[i] = a * x[i] + y[i];
}

int main(void) {
    std::ofstream csv("saxpy_log.csv");
    csv << "log2_N,N,ExecutionTime_ms,MaxError\n";

    for (int exp = 16; exp <= 29; exp++) {
        unsigned long long N = 1ULL << exp;
        float *x = nullptr, *y = nullptr, *d_x = nullptr, *d_y = nullptr;

        x = (float *)malloc(N * sizeof(float));
        y = (float *)malloc(N * sizeof(float));
        if (x == nullptr || y == nullptr) {
            printf("Skipping N = 2^%d: malloc failed\n", exp);
            continue;
        }

        if (cudaMalloc(&d_x, N * sizeof(float)) != cudaSuccess ||
            cudaMalloc(&d_y, N * sizeof(float)) != cudaSuccess) {
            printf("Skipping N = 2^%d: cudaMalloc failed\n", exp);
            free(x); free(y);
            continue;
        }

        for (unsigned long long i = 0; i < N; i++) {
            x[i] = 1.0f;
            y[i] = 2.0f;
        }

        cudaMemcpy(d_x, x, N * sizeof(float), cudaMemcpyHostToDevice);
        cudaMemcpy(d_y, y, N * sizeof(float), cudaMemcpyHostToDevice);

        cudaEvent_t start, stop;
        cudaEventCreate(&start);
        cudaEventCreate(&stop);
        cudaEventRecord(start);

        int threadsPerBlock = 256;
        int blocksPerGrid = (N + threadsPerBlock - 1) / threadsPerBlock;
        saxpy<<<blocksPerGrid, threadsPerBlock>>>(N, 2.0f, d_x, d_y);

        cudaError_t errSync = cudaDeviceSynchronize();
        cudaError_t errAsync = cudaGetLastError();

        cudaEventRecord(stop);
        cudaEventSynchronize(stop);

        float ms = 0.0f;
        cudaEventElapsedTime(&ms, start, stop);

        cudaMemcpy(y, d_y, N * sizeof(float), cudaMemcpyDeviceToHost);

        float maxError = 0.0f;
        for (unsigned long long i = 0; i < N; i++) {
            maxError = fmaxf(maxError, fabsf(y[i] - 4.0f));
        }

        printf("N = 2^%d (%llu elements): Execution time = %.3f ms, Max error = %f\n",
               exp, N, ms, maxError);

        csv << exp << "," << N << "," << ms << "," << maxError << "\n";

        cudaEventDestroy(start);
        cudaEventDestroy(stop);
        cudaFree(d_x);
        cudaFree(d_y);
        free(x);
        free(y);
    }

    csv.close();
    return 0;
}
```

This would output to `saxpy_log.csv` but we also need to graph it which it provided the python code to do so.

```python
import pandas as pd
import matplotlib.pyplot as plt

# Load CSV
df = pd.read_csv("saxpy_log.csv")

# Plot bar chart
plt.figure(figsize=(12, 6))
plt.bar(df["log2_N"], df["ExecutionTime_ms"], width=0.5)

plt.xlabel("log₂(N)")
plt.ylabel("Execution Time (ms)")
plt.title("SAXPY Kernel Execution Time vs Input Size (log scale)")
plt.xticks(df["log2_N"])  # show every log2(N) tick
plt.grid(axis="y", linestyle="--", alpha=0.7)

plt.tight_layout()
plt.savefig("saxpy_execution_time.png", dpi=300)
plt.show()
```

Which when ran resulted in the following graph.

![first graph](https://github.com/sweeksBigBlue/AI_Hardware/blob/main/code/week4/ch13/saxpy_timing.png)

But we can do better than this! I requested ChatGPT to generate a theoretical graph of the memory usage along with the timing from
its suggestion. I thought this would be a good peak into what our overall bandwidth usage versus timing would be like. Below is the
python code it provided and the generated chart!

```python
import pandas as pd
import matplotlib.pyplot as plt

# Load CSV
df = pd.read_csv("saxpy_log.csv")

# Compute bandwidth (in GB/s)
df["Bandwidth_GBps"] = (3 * df["N"] * 4) / (df["ExecutionTime_ms"] * 1e6)

# Create dual-axis plot
fig, ax1 = plt.subplots(figsize=(12, 6))

# Bar chart: execution time
bars = ax1.bar(df["log2_N"], df["ExecutionTime_ms"], width=0.5, label="Execution Time (ms)", color="skyblue")
ax1.set_xlabel("log₂(N)")
ax1.set_ylabel("Execution Time (ms)", color="blue")
ax1.tick_params(axis="y", labelcolor="blue")

# Line chart: bandwidth
ax2 = ax1.twinx()
ax2.plot(df["log2_N"], df["Bandwidth_GBps"], color="red", marker="o", label="Bandwidth (GB/s)")
ax2.set_ylabel("Effective Bandwidth (GB/s)", color="red")
ax2.tick_params(axis="y", labelcolor="red")

# Title and layout
plt.title("SAXPY Performance: Execution Time & Bandwidth vs log₂(N)")
fig.tight_layout()
plt.grid(True, axis="y", linestyle="--", alpha=0.6)

plt.savefig("saxpy_dual_axis.png", dpi=300)
plt.show()
```

![second graph](https://github.com/sweeksBigBlue/AI_Hardware/blob/main/code/week4/ch13/saxpy_TimingvMemory.png)

We are looking better but now lets see if we post the full bullet point four of the task into ChatGPT asking for CUDA and python code
what it will give for us. Again, trying not to lead it to much but first see how close to my desired result it can get. As you will
see below, it doesn't do a great job when left alone to its own devices.

```c++
#include <stdio.h>
#include <math.h>
#include <fstream>
#include <chrono>

__global__ void saxpy(int n, float a, float *x, float *y) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n)
        y[i] = a * x[i] + y[i];
}

int main(void) {
    std::ofstream csv("saxpy_profiled_log.csv");
    csv << "log2_N,N,KernelTime_ms,TotalTime_ms,MaxError\n";

    for (int exp = 16; exp <= 29; exp++) {
        auto total_start = std::chrono::high_resolution_clock::now();

        unsigned long long N = 1ULL << exp;
        float *x = nullptr, *y = nullptr, *d_x = nullptr, *d_y = nullptr;

        x = (float *)malloc(N * sizeof(float));
        y = (float *)malloc(N * sizeof(float));
        if (!x || !y) {
            printf("Skipping N = 2^%d: malloc failed\n", exp);
            continue;
        }

        if (cudaMalloc(&d_x, N * sizeof(float)) != cudaSuccess ||
            cudaMalloc(&d_y, N * sizeof(float)) != cudaSuccess) {
            printf("Skipping N = 2^%d: cudaMalloc failed\n", exp);
            free(x); free(y);
            continue;
        }

        for (unsigned long long i = 0; i < N; i++) {
            x[i] = 1.0f;
            y[i] = 2.0f;
        }

        cudaMemcpy(d_x, x, N * sizeof(float), cudaMemcpyHostToDevice);
        cudaMemcpy(d_y, y, N * sizeof(float), cudaMemcpyHostToDevice);

        // --- Measure kernel time only ---
        cudaEvent_t start, stop;
        cudaEventCreate(&start);
        cudaEventCreate(&stop);
        cudaEventRecord(start);

        int threadsPerBlock = 256;
        int blocksPerGrid = (N + threadsPerBlock - 1) / threadsPerBlock;
        saxpy<<<blocksPerGrid, threadsPerBlock>>>(N, 2.0f, d_x, d_y);

        cudaError_t errSync = cudaDeviceSynchronize();
        cudaError_t errAsync = cudaGetLastError();
        if (errSync != cudaSuccess) printf("Sync error at N=2^%d: %s\n", exp, cudaGetErrorString(errSync));
        if (errAsync != cudaSuccess) printf("Async error at N=2^%d: %s\n", exp, cudaGetErrorString(errAsync));

        cudaEventRecord(stop);
        cudaEventSynchronize(stop);

        float kernel_ms = 0.0f;
        cudaEventElapsedTime(&kernel_ms, start, stop);

        cudaMemcpy(y, d_y, N * sizeof(float), cudaMemcpyDeviceToHost);

        float maxError = 0.0f;
        for (unsigned long long i = 0; i < N; i++) {
            maxError = fmaxf(maxError, fabsf(y[i] - 4.0f));
        }

        auto total_end = std::chrono::high_resolution_clock::now();
        std::chrono::duration<double, std::milli> total_ms = total_end - total_start;

        printf("N = 2^%d (%llu): Kernel = %.3f ms, Total = %.3f ms, Max error = %f\n",
               exp, N, kernel_ms, total_ms.count(), maxError);

        csv << exp << "," << N << "," << kernel_ms << "," << total_ms.count() << "," << maxError << "\n";

        // Cleanup
        cudaEventDestroy(start);
        cudaEventDestroy(stop);
        cudaFree(d_x);
        cudaFree(d_y);
        free(x);
        free(y);
    }

    csv.close();
    return 0;
}
```

```python
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

# Load the CSV
df = pd.read_csv("saxpy_profiled_log.csv")

# Set bar width and positions
bar_width = 0.35
x = np.arange(len(df["log2_N"]))

# Create the plot
fig, ax = plt.subplots(figsize=(12, 6))

# Bars for kernel time
bars1 = ax.bar(x - bar_width/2, df["KernelTime_ms"], width=bar_width, label="Kernel Time (ms)", color="skyblue")

# Bars for total time
bars2 = ax.bar(x + bar_width/2, df["TotalTime_ms"], width=bar_width, label="Total Time (ms)", color="lightcoral")

# Labels and titles
ax.set_xlabel("log₂(N)")
ax.set_ylabel("Time (ms)")
ax.set_title("SAXPY: Kernel vs Total Execution Time")
ax.set_xticks(x)
ax.set_xticklabels(df["log2_N"])
ax.legend()

plt.grid(axis="y", linestyle="--", alpha=0.7)
plt.tight_layout()
plt.savefig("saxpy_kernel_vs_total.png", dpi=300)
plt.show()
```

![third graph](https://github.com/user-attachments/assets/eeb08047-90d6-46ac-9cd8-c9f1ab61fa08)

Okay, lets guide it now with some real granularity.

"Can we get more granularity and see the timing for each operation in the algorithm and visualize that?"

```c++
#include <stdio.h>
#include <math.h>
#include <fstream>
#include <chrono>

__global__ void saxpy(int n, float a, float *x, float *y) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n)
        y[i] = a * x[i] + y[i];
}

int main(void) {
    std::ofstream csv("saxpy_microbench_log.csv");
    csv << "log2_N,N,MallocTime_ms,CudaMallocTime_ms,MemcpyH2DTime_ms,KernelTime_ms,MemcpyD2HTime_ms,FreeTime_ms,MaxError\n";

    for (int exp = 16; exp <= 29; exp++) {
        unsigned long long N = 1ULL << exp;

        auto malloc_start = std::chrono::high_resolution_clock::now();
        float *x = (float *)malloc(N * sizeof(float));
        float *y = (float *)malloc(N * sizeof(float));
        auto malloc_end = std::chrono::high_resolution_clock::now();
        if (!x || !y) {
            printf("Skipping N = 2^%d: malloc failed\n", exp);
            continue;
        }
        std::chrono::duration<double, std::milli> malloc_time = malloc_end - malloc_start;

        // CUDA events
        cudaEvent_t startMalloc, stopMalloc;
        cudaEvent_t startH2D, stopH2D;
        cudaEvent_t startKernel, stopKernel;
        cudaEvent_t startD2H, stopD2H;

        cudaEventCreate(&startMalloc);
        cudaEventCreate(&stopMalloc);
        cudaEventCreate(&startH2D);
        cudaEventCreate(&stopH2D);
        cudaEventCreate(&startKernel);
        cudaEventCreate(&stopKernel);
        cudaEventCreate(&startD2H);
        cudaEventCreate(&stopD2H);

        // cudaMalloc
        cudaEventRecord(startMalloc);
        float *d_x = nullptr, *d_y = nullptr;
        cudaMalloc(&d_x, N * sizeof(float));
        cudaMalloc(&d_y, N * sizeof(float));
        cudaEventRecord(stopMalloc);
        cudaEventSynchronize(stopMalloc);

        // Initialize x and y
        for (unsigned long long i = 0; i < N; i++) {
            x[i] = 1.0f;
            y[i] = 2.0f;
        }

        // memcpy host-to-device
        cudaEventRecord(startH2D);
        cudaMemcpy(d_x, x, N * sizeof(float), cudaMemcpyHostToDevice);
        cudaMemcpy(d_y, y, N * sizeof(float), cudaMemcpyHostToDevice);
        cudaEventRecord(stopH2D);
        cudaEventSynchronize(stopH2D);

        // Kernel
        cudaEventRecord(startKernel);
        int threadsPerBlock = 256;
        int blocksPerGrid = (N + threadsPerBlock - 1) / threadsPerBlock;
        saxpy<<<blocksPerGrid, threadsPerBlock>>>(N, 2.0f, d_x, d_y);
        cudaDeviceSynchronize();
        cudaEventRecord(stopKernel);
        cudaEventSynchronize(stopKernel);

        // memcpy device-to-host
        cudaEventRecord(startD2H);
        cudaMemcpy(y, d_y, N * sizeof(float), cudaMemcpyDeviceToHost);
        cudaEventRecord(stopD2H);
        cudaEventSynchronize(stopD2H);

        // Compute error
        float maxError = 0.0f;
        for (unsigned long long i = 0; i < N; i++) {
            maxError = fmaxf(maxError, fabsf(y[i] - 4.0f));
        }

        // Free memory
        auto free_start = std::chrono::high_resolution_clock::now();
        cudaFree(d_x);
        cudaFree(d_y);
        free(x);
        free(y);
        auto free_end = std::chrono::high_resolution_clock::now();
        std::chrono::duration<double, std::milli> free_time = free_end - free_start;

        // Measure all CUDA times
        float cudaMalloc_ms, h2d_ms, kernel_ms, d2h_ms;
        cudaEventElapsedTime(&cudaMalloc_ms, startMalloc, stopMalloc);
        cudaEventElapsedTime(&h2d_ms, startH2D, stopH2D);
        cudaEventElapsedTime(&kernel_ms, startKernel, stopKernel);
        cudaEventElapsedTime(&d2h_ms, startD2H, stopD2H);

        printf("N = 2^%d: malloc=%.3fms cudaMalloc=%.3fms h2d=%.3fms kernel=%.3fms d2h=%.3fms free=%.3fms maxError=%f\n",
               exp, malloc_time.count(), cudaMalloc_ms, h2d_ms, kernel_ms, d2h_ms, free_time.count(), maxError);

        csv << exp << "," << N << ","
            << malloc_time.count() << ","
            << cudaMalloc_ms << ","
            << h2d_ms << ","
            << kernel_ms << ","
            << d2h_ms << ","
            << free_time.count() << ","
            << maxError << "\n";

        cudaEventDestroy(startMalloc);
        cudaEventDestroy(stopMalloc);
        cudaEventDestroy(startH2D);
        cudaEventDestroy(stopH2D);
        cudaEventDestroy(startKernel);
        cudaEventDestroy(stopKernel);
        cudaEventDestroy(startD2H);
        cudaEventDestroy(stopD2H);
    }

    csv.close();
    return 0;
}
```

And lets get some python code to actually plot this

"please give me a python script for plotting this, make sure you either do the y-axis as log scale or used a stacked bar graph."

```python
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

# Load the fine-grained CSV
df = pd.read_csv("saxpy_microbench_log.csv")

# Extract timing components
components = ["MallocTime_ms", "CudaMallocTime_ms", "MemcpyH2DTime_ms", "KernelTime_ms", "MemcpyD2HTime_ms", "FreeTime_ms"]
colors = ["#ff9999", "#66b3ff", "#99ff99", "#ffcc99", "#c2c2f0", "#ffb3e6"]

# Stack values
x = np.arange(len(df["log2_N"]))
bottom = np.zeros(len(df))

# Create the figure
fig, ax = plt.subplots(figsize=(14, 7))

# Stack each timing component
for comp, color in zip(components, colors):
    ax.bar(x, df[comp], bottom=bottom, label=comp.replace("_", " ").replace("ms", ""), color=color)
    bottom += df[comp]

# Labels and formatting
ax.set_xlabel("log₂(N)")
ax.set_ylabel("Time (ms) (log scale)")
ax.set_title("SAXPY Fine-Grained Timing Breakdown (Stacked, Log Y-Axis)")
ax.set_xticks(x)
ax.set_xticklabels(df["log2_N"])
ax.set_yscale('log')
ax.legend(loc="upper left", fontsize=9)
ax.grid(True, axis="y", linestyle="--", alpha=0.7)

plt.tight_layout()
plt.savefig("saxpy_finegrained_stacked_log.png", dpi=300)
plt.show()
```

![final graph](https://github.com/sweeksBigBlue/AI_Hardware/blob/main/code/week4/ch13/saxpy_granular.png)

Now that is what we want to see! We can now see in very clear granularity every operation that is going on and how much it is going
to cost us to run it. This gives us very clear visualization that this is not free and that this is not cheap, and that real work
has to be done to get these results. With this information we see that as N becomes smaller, the overhead cost of doing the GPU operations
isn't worth it, and that we should be careful of what we offload to the GPU manually. You can adjust this code lower, and I found that 
for operations of N=14 and less that the cost savings were no longer there for GPU run time.

## Challenge 14 
For this challenge we are going to be comparing the Fibonacci sequence and its results and CUDA. As this is a well known serial algorithm,
it will be good to look at the results and how the differences could be measured and weighed. For this, ChatGPT did end up giving me something
slightly different from the traditional timing and measurement, but this was still an interesting and informative measurement of the cost analysis
of doing Fibonacci on the GPU versus on the CPU. So I will start with the first prompt I asked ChatGPT.

"Okay we did CUDA code for saxpy yesterday, can we write CUDA code for the Fibonacci sequence for an N = 2^20? Include fine grained timing like we did."

I wanted to keep the number of iterations high similar to what we did with SAXPY because this would give me more representation, also with a very
small working set I've already seen that the transfer time will dominate the kernel running time and it would be obviously naive and the CPU would
absolutely outperform the GPU. So this is why I request such a large sequence of data for the format. Which leads to the following CUDA code.

```C++
// fib_cuda.cu
#include <stdio.h>
#include <cuda_runtime.h>

#define N (1 << 20)  // 2^20 = 1048576 elements

__device__ unsigned long long fibonacci(int n) {
    if (n <= 1) return n;
    unsigned long long a = 0, b = 1, c;
    for (int i = 2; i <= n; ++i) {
        c = a + b;
        a = b;
        b = c;
    }
    return b;
}

__global__ void fibonacci_kernel(int *input, unsigned long long *output, int n) {
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    if (idx < n) {
        output[idx] = fibonacci(input[idx]);
    }
}

int main() {
    int *h_input;
    unsigned long long *h_output;
    int *d_input;
    unsigned long long *d_output;

    size_t input_size = N * sizeof(int);
    size_t output_size = N * sizeof(unsigned long long);

    // Allocate host memory
    h_input = (int *)malloc(input_size);
    h_output = (unsigned long long *)malloc(output_size);

    // Initialize input (you can customize this)
    for (int i = 0; i < N; ++i) {
        h_input[i] = i % 50; // Limit Fibonacci numbers to prevent overflow
    }

    // Allocate device memory
    cudaMalloc((void **)&d_input, input_size);
    cudaMalloc((void **)&d_output, output_size);

    // Timing events
    cudaEvent_t start_total, stop_total;
    cudaEvent_t start_h2d, stop_h2d;
    cudaEvent_t start_kernel, stop_kernel;
    cudaEvent_t start_d2h, stop_d2h;

    cudaEventCreate(&start_total);
    cudaEventCreate(&stop_total);
    cudaEventCreate(&start_h2d);
    cudaEventCreate(&stop_h2d);
    cudaEventCreate(&start_kernel);
    cudaEventCreate(&stop_kernel);
    cudaEventCreate(&start_d2h);
    cudaEventCreate(&stop_d2h);

    cudaEventRecord(start_total);

    // Host to Device Copy
    cudaEventRecord(start_h2d);
    cudaMemcpy(d_input, h_input, input_size, cudaMemcpyHostToDevice);
    cudaEventRecord(stop_h2d);

    // Kernel Launch
    int threads_per_block = 256;
    int blocks_per_grid = (N + threads_per_block - 1) / threads_per_block;
    cudaEventRecord(start_kernel);
    fibonacci_kernel<<<blocks_per_grid, threads_per_block>>>(d_input, d_output, N);
    cudaEventRecord(stop_kernel);

    // Device to Host Copy
    cudaEventRecord(start_d2h);
    cudaMemcpy(h_output, d_output, output_size, cudaMemcpyDeviceToHost);
    cudaEventRecord(stop_d2h);

    cudaEventRecord(stop_total);

    // Wait for all to complete
    cudaEventSynchronize(stop_total);

    // Measure times
    float time_total = 0, time_h2d = 0, time_kernel = 0, time_d2h = 0;
    cudaEventElapsedTime(&time_total, start_total, stop_total);
    cudaEventElapsedTime(&time_h2d, start_h2d, stop_h2d);
    cudaEventElapsedTime(&time_kernel, start_kernel, stop_kernel);
    cudaEventElapsedTime(&time_d2h, start_d2h, stop_d2h);

    // Print timing results
    printf("=== Timing results (N = %d) ===\n", N);
    printf("Total time          : %.4f ms\n", time_total);
    printf("Host to Device time : %.4f ms\n", time_h2d);
    printf("Kernel execution    : %.4f ms\n", time_kernel);
    printf("Device to Host time : %.4f ms\n", time_d2h);

    // Optionally, check a few results
    printf("Sample output:\n");
    for (int i = 0; i < 10; ++i) {
        printf("Fib(%d) = %llu\n", h_input[i], h_output[i]);
    }

    // Clean up
    free(h_input);
    free(h_output);
    cudaFree(d_input);
    cudaFree(d_output);

    cudaEventDestroy(start_total);
    cudaEventDestroy(stop_total);
    cudaEventDestroy(start_h2d);
    cudaEventDestroy(stop_h2d);
    cudaEventDestroy(start_kernel);
    cudaEventDestroy(stop_kernel);
    cudaEventDestroy(start_d2h);
    cudaEventDestroy(stop_d2h);

    return 0;
}
```

Okay so this is great! But I need visual information. This code obviously isn't going to print any noticeable results and as I've said
in other parts of this blog I'm a visual learner. So I request that ChatGPT clean that section up for me as well.

"Lets have this CUDA code output to a csv please"

Which produced the following code.

```c++
// fib_cuda.cu
#include <stdio.h>
#include <stdlib.h>
#include <cuda_runtime.h>

#define N (1 << 20)  // 2^20 = 1048576 elements
#define CSV_FILENAME "fib_timing_results.csv"

__device__ unsigned long long fibonacci(int n) {
    if (n <= 1) return n;
    unsigned long long a = 0, b = 1, c;
    for (int i = 2; i <= n; ++i) {
        c = a + b;
        a = b;
        b = c;
    }
    return b;
}

__global__ void fibonacci_kernel(int *input, unsigned long long *output, int n) {
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    if (idx < n) {
        output[idx] = fibonacci(input[idx]);
    }
}

int main() {
    int *h_input;
    unsigned long long *h_output;
    int *d_input;
    unsigned long long *d_output;

    size_t input_size = N * sizeof(int);
    size_t output_size = N * sizeof(unsigned long long);

    // Allocate host memory
    h_input = (int *)malloc(input_size);
    h_output = (unsigned long long *)malloc(output_size);

    // Initialize input (limit to avoid overflow)
    for (int i = 0; i < N; ++i) {
        h_input[i] = i % 50;
    }

    // Allocate device memory
    cudaMalloc((void **)&d_input, input_size);
    cudaMalloc((void **)&d_output, output_size);

    // Create timing events
    cudaEvent_t start_total, stop_total;
    cudaEvent_t start_h2d, stop_h2d;
    cudaEvent_t start_kernel, stop_kernel;
    cudaEvent_t start_d2h, stop_d2h;

    cudaEventCreate(&start_total);
    cudaEventCreate(&stop_total);
    cudaEventCreate(&start_h2d);
    cudaEventCreate(&stop_h2d);
    cudaEventCreate(&start_kernel);
    cudaEventCreate(&stop_kernel);
    cudaEventCreate(&start_d2h);
    cudaEventCreate(&stop_d2h);

    cudaEventRecord(start_total);

    // Host to Device Copy
    cudaEventRecord(start_h2d);
    cudaMemcpy(d_input, h_input, input_size, cudaMemcpyHostToDevice);
    cudaEventRecord(stop_h2d);

    // Kernel Launch
    int threads_per_block = 256;
    int blocks_per_grid = (N + threads_per_block - 1) / threads_per_block;
    cudaEventRecord(start_kernel);
    fibonacci_kernel<<<blocks_per_grid, threads_per_block>>>(d_input, d_output, N);
    cudaEventRecord(stop_kernel);

    // Device to Host Copy
    cudaEventRecord(start_d2h);
    cudaMemcpy(h_output, d_output, output_size, cudaMemcpyDeviceToHost);
    cudaEventRecord(stop_d2h);

    cudaEventRecord(stop_total);

    // Synchronize
    cudaEventSynchronize(stop_total);

    // Measure times
    float time_total = 0, time_h2d = 0, time_kernel = 0, time_d2h = 0;
    cudaEventElapsedTime(&time_total, start_total, stop_total);
    cudaEventElapsedTime(&time_h2d, start_h2d, stop_h2d);
    cudaEventElapsedTime(&time_kernel, start_kernel, stop_kernel);
    cudaEventElapsedTime(&time_d2h, start_d2h, stop_d2h);

    // Print timing results
    printf("=== Timing results (N = %d) ===\n", N);
    printf("Total time          : %.4f ms\n", time_total);
    printf("Host to Device time : %.4f ms\n", time_h2d);
    printf("Kernel execution    : %.4f ms\n", time_kernel);
    printf("Device to Host time : %.4f ms\n", time_d2h);

    // Save to CSV
    FILE *fp = fopen(CSV_FILENAME, "w");
    if (fp != NULL) {
        fprintf(fp, "N,HostToDevice (ms),Kernel (ms),DeviceToHost (ms),Total (ms)\n");
        fprintf(fp, "%d,%.6f,%.6f,%.6f,%.6f\n", N, time_h2d, time_kernel, time_d2h, time_total);
        fclose(fp);
        printf("Timing data saved to %s\n", CSV_FILENAME);
    } else {
        printf("Failed to open file %s for writing.\n", CSV_FILENAME);
    }

    // Optionally check some results
    printf("Sample output:\n");
    for (int i = 0; i < 10; ++i) {
        printf("Fib(%d) = %llu\n", h_input[i], h_output[i]);
    }

    // Clean up
    free(h_input);
    free(h_output);
    cudaFree(d_input);
    cudaFree(d_output);

    cudaEventDestroy(start_total);
    cudaEventDestroy(stop_total);
    cudaEventDestroy(start_h2d);
    cudaEventDestroy(stop_h2d);
    cudaEventDestroy(start_kernel);
    cudaEventDestroy(stop_kernel);
    cudaEventDestroy(start_d2h);
    cudaEventDestroy(stop_d2h);

    return 0;
}
```

Now I have CUDA code that outputs to a CSV that I can graph! But ChatGPT didn't provide a graphing script so I should probably get one of those
so I can start assessing the data.

"Yes lets have a csv generate a bar graph, remember I want log for each axis"

Which produces the following Python script that I can run.

```python
# fib_plotter.py
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

# Read CSV
csv_file = 'fib_timing_results.csv'
data = pd.read_csv(csv_file)

# Extract data
N = data['N']
host_to_device = data['HostToDevice (ms)']
kernel = data['Kernel (ms)']
device_to_host = data['DeviceToHost (ms)']
total = data['Total (ms)']

# Plot settings
fig, ax = plt.subplots(figsize=(10, 6))

# Plot each component stacked
bar_width = 0.4

# Because you want separate bars for each timing component, stacked style
ax.bar(N, host_to_device, width=bar_width, label='Host to Device')
ax.bar(N, kernel, width=bar_width, bottom=host_to_device, label='Kernel Execution')
ax.bar(N, device_to_host, width=bar_width, bottom=host_to_device+kernel, label='Device to Host')

# Plot total as a separate marker
ax.plot(N, total, 'ko--', label='Total Time', markersize=8)

# Set log scale for both axes
ax.set_xscale('log')
ax.set_yscale('log')

# Labels and title
ax.set_xlabel('N (input size)', fontsize=14)
ax.set_ylabel('Time (ms)', fontsize=14)
ax.set_title('CUDA Fibonacci Timing Breakdown', fontsize=16)
ax.legend()

# Grid for better readability
ax.grid(True, which="both", ls="--", linewidth=0.5)

# Save figure
plt.tight_layout()
plt.savefig('fib_timing_plot.png', dpi=300)
plt.show()
```

So I run the code but it isn't quite what I wanted. See it only is plotting for N=2^20. But really, we want to see the change over time for a few
different Fibonacci numbers so I can compare the GPU change over time. This output is good, but not really where I need to be because it isn't giving
the values I am looking for and I needed to be more specific in my prompt. So I adjust for this.

"Okay, lets modify our CUDA code so that it runs a fib sequence from 2^3 to 2^20 so I can see the difference. I want it to put out to the same csv, please make sure we are profiling everything we did with our final saxpy granular code."

Okay so this shouldn't change the CSV and should allow us to get deeper insights. I also re-adjusted so it gives the exact same profiling I asked for
on the saxpy example, because it was only giving transfers and execution time. I want more overhead to compare against to see the total time being
spent and what the blockers are. Which returns the following CUDA code.

```C++
// fib_benchmark.cu
#include <stdio.h>
#include <stdlib.h>
#include <cuda_runtime.h>

#define CSV_FILENAME "fib_timing_results.csv"

__device__ unsigned long long fibonacci(int n) {
    if (n <= 1) return n;
    unsigned long long a = 0, b = 1, c;
    for (int i = 2; i <= n; ++i) {
        c = a + b;
        a = b;
        b = c;
    }
    return b;
}

__global__ void fibonacci_kernel(int *input, unsigned long long *output, int n) {
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    if (idx < n) {
        output[idx] = fibonacci(input[idx]);
    }
}

void run_fibonacci(int n, FILE* fp) {
    int *h_input = nullptr;
    unsigned long long *h_output = nullptr;
    int *d_input = nullptr;
    unsigned long long *d_output = nullptr;

    size_t input_size = n * sizeof(int);
    size_t output_size = n * sizeof(unsigned long long);

    h_input = (int *)malloc(input_size);
    h_output = (unsigned long long *)malloc(output_size);

    if (!h_input || !h_output) {
        printf("Host memory allocation failed for N = %d\n", n);
        return;
    }

    // Initialize input
    for (int i = 0; i < n; ++i) {
        h_input[i] = i % 50;  // Limit Fibonacci input to prevent overflow
    }

    cudaMalloc((void **)&d_input, input_size);
    cudaMalloc((void **)&d_output, output_size);

    if (!d_input || !d_output) {
        printf("Device memory allocation failed for N = %d\n", n);
        free(h_input);
        free(h_output);
        return;
    }

    // Timing events
    cudaEvent_t start_total, stop_total;
    cudaEvent_t start_h2d, stop_h2d;
    cudaEvent_t start_kernel, stop_kernel;
    cudaEvent_t start_d2h, stop_d2h;

    cudaEventCreate(&start_total);
    cudaEventCreate(&stop_total);
    cudaEventCreate(&start_h2d);
    cudaEventCreate(&stop_h2d);
    cudaEventCreate(&start_kernel);
    cudaEventCreate(&stop_kernel);
    cudaEventCreate(&start_d2h);
    cudaEventCreate(&stop_d2h);

    // Start total timer
    cudaEventRecord(start_total);

    // Host to Device
    cudaEventRecord(start_h2d);
    cudaMemcpy(d_input, h_input, input_size, cudaMemcpyHostToDevice);
    cudaEventRecord(stop_h2d);

    // Launch kernel
    int threads_per_block = 256;
    int blocks_per_grid = (n + threads_per_block - 1) / threads_per_block;
    cudaEventRecord(start_kernel);
    fibonacci_kernel<<<blocks_per_grid, threads_per_block>>>(d_input, d_output, n);
    cudaEventRecord(stop_kernel);

    // Device to Host
    cudaEventRecord(start_d2h);
    cudaMemcpy(h_output, d_output, output_size, cudaMemcpyDeviceToHost);
    cudaEventRecord(stop_d2h);

    // Stop total timer
    cudaEventRecord(stop_total);

    // Wait for all events to complete
    cudaEventSynchronize(stop_total);

    // Measure elapsed times
    float time_total = 0, time_h2d = 0, time_kernel = 0, time_d2h = 0;
    cudaEventElapsedTime(&time_total, start_total, stop_total);
    cudaEventElapsedTime(&time_h2d, start_h2d, stop_h2d);
    cudaEventElapsedTime(&time_kernel, start_kernel, stop_kernel);
    cudaEventElapsedTime(&time_d2h, start_d2h, stop_d2h);

    // Log timing to console
    printf("N = %d: Host2Device = %.6f ms, Kernel = %.6f ms, Device2Host = %.6f ms, Total = %.6f ms\n",
        n, time_h2d, time_kernel, time_d2h, time_total);

    // Write to CSV
    if (fp != NULL) {
        fprintf(fp, "%d,%.6f,%.6f,%.6f,%.6f\n", n, time_h2d, time_kernel, time_d2h, time_total);
    }

    // Cleanup
    free(h_input);
    free(h_output);
    cudaFree(d_input);
    cudaFree(d_output);

    cudaEventDestroy(start_total);
    cudaEventDestroy(stop_total);
    cudaEventDestroy(start_h2d);
    cudaEventDestroy(stop_h2d);
    cudaEventDestroy(start_kernel);
    cudaEventDestroy(stop_kernel);
    cudaEventDestroy(start_d2h);
    cudaEventDestroy(stop_d2h);
}

int main() {
    printf("Starting Fibonacci CUDA Benchmark...\n");

    // Open CSV file
    FILE *fp = fopen(CSV_FILENAME, "w");
    if (fp == NULL) {
        printf("Failed to open %s for writing.\n", CSV_FILENAME);
        return -1;
    }

    // Write CSV header
    fprintf(fp, "N,HostToDevice (ms),Kernel (ms),DeviceToHost (ms),Total (ms)\n");

    // Sweep N from 2^3 to 2^20
    for (int exp = 3; exp <= 20; ++exp) {
        int n = 1 << exp;
        run_fibonacci(n, fp);
    }

    fclose(fp);

    printf("Benchmark complete. Timing data saved to %s\n", CSV_FILENAME);
    return 0;
}
```

Wonderful! But our plotter needs to be updated to handle this. ChatGPT suggests this as a next step for our system so I prompt it to please update the
python script and it gives the following code.

```python
# fib_plotter.py
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

# Read CSV
csv_file = 'fib_timing_results.csv'
data = pd.read_csv(csv_file)

# Extract data
N = data['N']
host_to_device = data['HostToDevice (ms)']
kernel = data['Kernel (ms)']
device_to_host = data['DeviceToHost (ms)']
total = data['Total (ms)']

# Settings
bar_width = 0.25
index = np.arange(len(N))  # indexes for grouped bars

fig, ax = plt.subplots(figsize=(12, 8))

# Plot grouped bars
ax.bar(index - bar_width, host_to_device, width=bar_width, label='Host to Device', alpha=0.8)
ax.bar(index, kernel, width=bar_width, label='Kernel Execution', alpha=0.8)
ax.bar(index + bar_width, device_to_host, width=bar_width, label='Device to Host', alpha=0.8)

# Plot total time as dashed line
ax.plot(index, total, 'k--o', label='Total Time', markersize=6)

# Log scale for both axes
ax.set_yscale('log')
ax.set_xscale('log')

# X-ticks as powers of 2 (N values)
ax.set_xticks(index)
ax.set_xticklabels([f"$2^{{{int(np.log2(n))}}}$" for n in N], rotation=45)

# Labels and title
ax.set_xlabel('Input Size (N)', fontsize=16)
ax.set_ylabel('Time (ms)', fontsize=16)
ax.set_title('CUDA Fibonacci Fine-Grained Timing (Log-Log Scale)', fontsize=18)
ax.legend(fontsize=12)
ax.grid(True, which='both', linestyle='--', linewidth=0.5)

# Adjust layout
plt.tight_layout()

# Save high-res image
plt.savefig('fib_timing_grouped_plot.png', dpi=300)
plt.show()
```

But it also gives me the following image:

![Plotter Fib 1](https://github.com/user-attachments/assets/3baa6b4f-c8ea-4c78-be7b-78f7ca919e56)

And that is definitely not correct or what I want. So I feed in another prompt with this image asking for it to be fixed.

"something is wrong with our plotter code"

ChatGPT appears to have failed a few things here like squishing the x-axis (to be fair I did ask for that), and has not distinguished between different
values of the running program so there is no visualization between the differences. It also is just looking at one value. So it provides a fixed grapher
for me.

```python
# fixed_fib_plotter.py
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

# Read CSV
csv_file = 'fib_timing_results.csv'
data = pd.read_csv(csv_file)

# Extract data
N = data['N'].to_numpy()
host_to_device = data['HostToDevice (ms)'].to_numpy()
kernel = data['Kernel (ms)'].to_numpy()
device_to_host = data['DeviceToHost (ms)'].to_numpy()
total = data['Total (ms)'].to_numpy()

# Settings
bar_width_fraction = 0.2  # fraction of distance between points
log_N = np.log2(N)
dx = 2 ** (log_N - 0.15)  # left offset for first bar
bar_widths = 2 ** (log_N - 0.7)  # dynamic bar width proportional to x-spacing

fig, ax = plt.subplots(figsize=(12, 8))

# Plot each group: slight shift around real N values
ax.bar(N * 0.8, host_to_device, width=bar_widths, label='Host to Device', alpha=0.8)
ax.bar(N, kernel, width=bar_widths, label='Kernel Execution', alpha=0.8)
ax.bar(N * 1.2, device_to_host, width=bar_widths, label='Device to Host', alpha=0.8)

# Plot total time
ax.plot(N, total, 'k--o', label='Total Time', markersize=6)

# Set log-log scale
ax.set_xscale('log')
ax.set_yscale('log')

# X-ticks at exact N values
ax.set_xticks(N)
ax.get_xaxis().set_major_formatter(plt.ScalarFormatter())
ax.set_xticklabels([f"$2^{{{int(np.log2(n))}}}$" for n in N], rotation=45)

# Labels and title
ax.set_xlabel('Input Size (N)', fontsize=16)
ax.set_ylabel('Time (ms)', fontsize=16)
ax.set_title('CUDA Fibonacci Fine-Grained Timing (Log-Log Scale)', fontsize=18)
ax.legend(fontsize=12)
ax.grid(True, which='both', linestyle='--', linewidth=0.5)

# Layout and save
plt.tight_layout()
plt.savefig('fib_timing_grouped_fixed.png', dpi=300)
plt.show()
```

Which again gives me a failed graph that does not look that of the SAXPY that I did in the previous channel.

![Fib Plotter 2](https://github.com/user-attachments/assets/dad9ff8f-1633-4758-a41f-36b62511712b)

It seems we are doing an overlap and the x-axis is still squished for myself. I again post the picture with the following prompt:

"Can we make this a stacked bar graph like we did with saxpy?"

Which leads to the following adjusted Python script.

```python
# fib_plotter_stacked.py
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

# Read CSV
csv_file = 'fib_timing_results.csv'
data = pd.read_csv(csv_file)

# Extract data
N = data['N'].to_numpy()
host_to_device = data['HostToDevice (ms)'].to_numpy()
kernel = data['Kernel (ms)'].to_numpy()
device_to_host = data['DeviceToHost (ms)'].to_numpy()
total = data['Total (ms)'].to_numpy()

# Settings
fig, ax = plt.subplots(figsize=(12, 8))

# Plot stacked bars
ax.bar(N, host_to_device, label='Host to Device', alpha=0.8)
ax.bar(N, kernel, bottom=host_to_device, label='Kernel Execution', alpha=0.8)
ax.bar(N, device_to_host, bottom=host_to_device+kernel, label='Device to Host', alpha=0.8)

# Plot total time as dashed line
ax.plot(N, total, 'k--o', label='Total Time', markersize=6)

# Log scale
ax.set_xscale('log')
ax.set_yscale('log')

# X-ticks at powers of 2
ax.set_xticks(N)
ax.get_xaxis().set_major_formatter(plt.ScalarFormatter())
ax.set_xticklabels([f"$2^{{{int(np.log2(n))}}}$" for n in N], rotation=45)

# Labels and title
ax.set_xlabel('Input Size (N)', fontsize=16)
ax.set_ylabel('Time (ms)', fontsize=16)
ax.set_title('CUDA Fibonacci Fine-Grained Timing (Log-Log Scale, Stacked Bars)', fontsize=18)
ax.legend(fontsize=12)
ax.grid(True, which='both', linestyle='--', linewidth=0.5)

# Layout and save
plt.tight_layout()
plt.savefig('fib_timing_stacked_plot.png', dpi=300)
plt.show()
```

Giving the following graph.

![Fib Plotter 3](https://github.com/user-attachments/assets/e2348131-37a2-48c3-8df7-52d4b70be404)

That is still not correct! Getting closer though (it takes me way too long to realize that the x-axis is the issue). I ask for further changes providing
this screen grab showing the error and get the following python script and another failed example.

```python
# fib_plotter_stacked_fixed.py
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

# Read CSV
csv_file = 'fib_timing_results.csv'
data = pd.read_csv(csv_file)

# Extract data
N = data['N'].to_numpy()
host_to_device = data['HostToDevice (ms)'].to_numpy()
kernel = data['Kernel (ms)'].to_numpy()
device_to_host = data['DeviceToHost (ms)'].to_numpy()
total = data['Total (ms)'].to_numpy()

# Settings
fig, ax = plt.subplots(figsize=(12, 8))

# Dynamic width for bars based on log spacing
log_N = np.log2(N)
widths = np.diff(np.concatenate(([log_N[0] - (log_N[1] - log_N[0])], log_N)))  # approximate
bar_widths = 2 ** (widths * 0.8)  # slightly compressed for visual spacing

# Plot stacked bars (now dynamically sized)
ax.bar(N, host_to_device, width=bar_widths, align='center', label='Host to Device', alpha=0.9, edgecolor='black')
ax.bar(N, kernel, width=bar_widths, bottom=host_to_device, align='center', label='Kernel Execution', alpha=0.9, edgecolor='black')
ax.bar(N, device_to_host, width=bar_widths, bottom=host_to_device+kernel, align='center', label='Device to Host', alpha=0.9, edgecolor='black')

# Plot total time
ax.plot(N, total, 'k--o', label='Total Time', markersize=6)

# Log scales
ax.set_xscale('log')
ax.set_yscale('log')

# X-ticks
ax.set_xticks(N)
ax.get_xaxis().set_major_formatter(plt.ScalarFormatter())
ax.set_xticklabels([f"$2^{{{int(np.log2(n))}}}$" for n in N], rotation=45)

# Labels and title
ax.set_xlabel('Input Size (N)', fontsize=16)
ax.set_ylabel('Time (ms)', fontsize=16)
ax.set_title('CUDA Fibonacci Fine-Grained Timing (Log-Log, Stacked Bars)', fontsize=18)
ax.legend(fontsize=12)
ax.grid(True, which='both', linestyle='--', linewidth=0.5)

# Layout
plt.tight_layout()
plt.savefig('fib_timing_stacked_fixed.png', dpi=300)
plt.show()
```

![Fib Plotter 4](https://github.com/user-attachments/assets/9c1de818-a715-4818-833e-9861dc3e2082)

I finally recognize my issue with the x-axis and request that it adjusts this and gets rid of the x-axis to get more readable results as I finally
recognize that my x-axis is log2 and not log10. This request leads to the following results. I also have to request that the graphs align up with the
power of 2 that the results are reading as they are originally skewed.

```python
# fib_plotter_linearx_powerindex.py
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

# Read CSV
csv_file = 'fib_timing_results.csv'
data = pd.read_csv(csv_file)

# Extract data
N = data['N'].to_numpy()
host_to_device = data['HostToDevice (ms)'].to_numpy()
kernel = data['Kernel (ms)'].to_numpy()
device_to_host = data['DeviceToHost (ms)'].to_numpy()
total = data['Total (ms)'].to_numpy()

# X-axis based on log2(N) directly
x_pos = np.log2(N).astype(int)  # exponents 3, 4, ..., 20

# Settings
fig, ax = plt.subplots(figsize=(14, 8))
bar_width = 0.6  # wide bars now that X is nice and spaced

# Plot stacked bars
ax.bar(x_pos, host_to_device, width=bar_width, label='Host to Device', alpha=0.9, edgecolor='black')
ax.bar(x_pos, kernel, width=bar_width, bottom=host_to_device, label='Kernel Execution', alpha=0.9, edgecolor='black')
ax.bar(x_pos, device_to_host, width=bar_width, bottom=host_to_device+kernel, label='Device to Host', alpha=0.9, edgecolor='black')

# Plot total time
ax.plot(x_pos, total, 'k--o', label='Total Time', markersize=6)

# Axes
ax.set_yscale('log')
ax.set_xticks(x_pos)
ax.set_xticklabels([f"$2^{{{exp}}}$" for exp in x_pos], rotation=45)

# Labels and title
ax.set_xlabel('Input Size (N)', fontsize=16)
ax.set_ylabel('Time (ms)', fontsize=16)
ax.set_title('CUDA Fibonacci Fine-Grained Timing (Exponent-Aligned X, Log Y, Stacked Bars)', fontsize=18)
ax.legend(fontsize=12)
ax.grid(True, which='both', linestyle='--', linewidth=0.5)

# Layout
plt.tight_layout()
plt.savefig('fib_timing_powerindex_stacked.png', dpi=300)
plt.show()
```

![Fib Final Plotter](https://github.com/sweeksBigBlue/AI_Hardware/blob/feat/doc/code/week4/ch14/fib_cuda.png)

Perfect! So we can now see our GPU Fib processing. Just like saxpy I see that the first running result leads to a longer startup, and that the
total time grows with the size. It also looks reasonable as expected that the time spent in the GPU is transferring between different elements and not
really doing calculations. So this looks as expected from what I saw in saxpy. Now, I need a CPU version.

"I would now like to compare a simple sequential implementation with my CUDA implementation."

Which produces the following code and prompt.

```c++
// fib_benchmark_cpu.cpp
#include <stdio.h>
#include <stdlib.h>
#include <chrono>
#include <vector>

#define CSV_FILENAME "fib_timing_results_cpu.csv"

unsigned long long fibonacci(int n) {
    if (n <= 1) return n;
    unsigned long long a = 0, b = 1, c;
    for (int i = 2; i <= n; ++i) {
        c = a + b;
        a = b;
        b = c;
    }
    return b;
}

void run_fibonacci_cpu(int n, FILE* fp) {
    std::vector<int> input(n);
    std::vector<unsigned long long> output(n);

    // Initialize input
    for (int i = 0; i < n; ++i) {
        input[i] = i % 50;  // Keep numbers small to avoid huge Fibonacci results
    }

    // Start timing
    auto start = std::chrono::high_resolution_clock::now();

    // Sequential computation
    for (int i = 0; i < n; ++i) {
        output[i] = fibonacci(input[i]);
    }

    // Stop timing
    auto stop = std::chrono::high_resolution_clock::now();
    std::chrono::duration<float, std::milli> duration_ms = stop - start;

    // Print and write timing
    printf("CPU N = %d: Time = %.6f ms\n", n, duration_ms.count());

    if (fp != NULL) {
        fprintf(fp, "%d,%.6f\n", n, duration_ms.count());
    }
}

int main() {
    printf("Starting CPU Fibonacci Benchmark...\n");

    // Open CSV
    FILE *fp = fopen(CSV_FILENAME, "w");
    if (fp == NULL) {
        printf("Failed to open %s for writing.\n", CSV_FILENAME);
        return -1;
    }

    // Write header
    fprintf(fp, "N,CPU Time (ms)\n");

    // Sweep 2^3 to 2^20
    for (int exp = 3; exp <= 20; ++exp) {
        int n = 1 << exp;
        run_fibonacci_cpu(n, fp);
    }

    fclose(fp);

    printf("Benchmark complete. Timing data saved to %s\n", CSV_FILENAME);
    return 0;
}
```

![Plotter suggestion fib](https://github.com/user-attachments/assets/5a966c25-4ac7-49d9-8633-77f7cedc1227)

And yes, I would like both of these results so I say that exactly "yes, please give me both of these bullet points" 

Which gives me these final results:

```python
# merge_fib_results.py
import pandas as pd

# Load both CSVs
cuda_df = pd.read_csv('fib_timing_results.csv')
cpu_df = pd.read_csv('fib_timing_results_cpu.csv')

# Merge them on 'N'
merged_df = pd.merge(cuda_df, cpu_df, on='N')

# Save merged CSV
merged_df.to_csv('fib_timing_combined.csv', index=False)

print("Merged CSV saved as fib_timing_combined.csv")
```

```python
# fib_plotter_cpu_vs_cuda.py
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

# Read merged CSV
csv_file = 'fib_timing_combined.csv'
data = pd.read_csv(csv_file)

# Extract data
N = data['N'].to_numpy()
host_to_device = data['HostToDevice (ms)'].to_numpy()
kernel = data['Kernel (ms)'].to_numpy()
device_to_host = data['DeviceToHost (ms)'].to_numpy()
total_cuda = data['Total (ms)'].to_numpy()
cpu_time = data['CPU Time (ms)'].to_numpy()

# Map N to exponents (x-axis)
x_pos = np.log2(N).astype(int)  # Exponents 3-20

# Settings
fig, ax = plt.subplots(figsize=(14, 8))
bar_width = 0.6

# Plot stacked bars for CUDA breakdown
ax.bar(x_pos, host_to_device, width=bar_width, label='Host to Device', alpha=0.9, edgecolor='black')
ax.bar(x_pos, kernel, width=bar_width, bottom=host_to_device, label='Kernel Execution', alpha=0.9, edgecolor='black')
ax.bar(x_pos, device_to_host, width=bar_width, bottom=host_to_device+kernel, label='Device to Host', alpha=0.9, edgecolor='black')

# Plot total CUDA time
ax.plot(x_pos, total_cuda, 'k--o', label='CUDA Total Time', markersize=6)

# Plot CPU time
ax.plot(x_pos, cpu_time, 'r--^', label='CPU Sequential Time', markersize=6)

# Log scale for y
ax.set_yscale('log')

# X-ticks and labels
ax.set_xticks(x_pos)
ax.set_xticklabels([f"$2^{{{exp}}}$" for exp in x_pos], rotation=45)

# Labels and title
ax.set_xlabel('Input Size (N)', fontsize=16)
ax.set_ylabel('Time (ms)', fontsize=16)
ax.set_title('CUDA vs CPU Fibonacci Timing (Log Y, Linear X)', fontsize=18)
ax.legend(fontsize=12)
ax.grid(True, which='both', linestyle='--', linewidth=0.5)

# Layout and save
plt.tight_layout()
plt.savefig('fib_cpu_vs_cuda_timing.png', dpi=300)
plt.show()
```

![final graph](https://github.com/sweeksBigBlue/AI_Hardware/blob/feat/doc/code/week4/ch14/fib_gpvcpu.png)

Which wow! My GPU implementation does outperform the CPU but not by much. Why is this? Well, if we look at how ChatGPT did the Fib sequence it is
actually using a fairly naive parallel version of the algorithm and not the usual recursive function. This will obviously favor the CPU, I also do it
for a megabyte of data in integer transfers, so it is also a very large memory lookup and overhead, where we just need to do the copy and pass for 
the GPU. Even then, the CPU is not substantially slower, just a single order of magnitude. So if I had done the recursive methodology I expect the CPU
to outperform the GPU significantly.

# Week 5 Challenges

## Challenge 16

For this challenge we wanted to create a SAXPY creation of MLP. To do this I gave the following screenshot prompt to ChatGPT to get a good result.
I'm trying to be more and more verbose in my explanations and requests from the LLM to get as precise of a working point as I can to grow from this
point.

![First Question](https://github.com/user-attachments/assets/d84c4e70-837d-4606-87c7-576aaa22ed27)

Which gave me these final code and rues

```c++
#include <iostream>
#include <cstdlib>
#include <cmath>

#define INPUT_NODES 4
#define HIDDEN_NODES 5
#define OUTPUT_NODES 1

__device__ float sigmoid(float x) {
    return 1.0f / (1.0f + expf(-x));
}

__global__ void forward_pass_kernel(
    float *input,
    float *weights_input_hidden,
    float *bias_hidden,
    float *weights_hidden_output,
    float *bias_output,
    float *output
) {
    // Shared memory for hidden activations
    __shared__ float hidden_activations[HIDDEN_NODES];

    int tid = threadIdx.x;

    // Calculate hidden activations
    if (tid < HIDDEN_NODES) {
        float sum = 0.0f;
        for (int i = 0; i < INPUT_NODES; ++i) {
            sum += input[i] * weights_input_hidden[tid * INPUT_NODES + i];
        }
        sum += bias_hidden[tid];
        hidden_activations[tid] = sigmoid(sum);
    }

    __syncthreads();

    // Output neuron computation (only one thread does this)
    if (tid == 0) {
        float sum = 0.0f;
        for (int i = 0; i < HIDDEN_NODES; ++i) {
            sum += hidden_activations[i] * weights_hidden_output[i];
        }
        sum += *bias_output;
        *output = sigmoid(sum);
    }
}

int main() {
    float h_input[INPUT_NODES] = {0.5f, 0.1f, 0.3f, 0.9f};
    float h_weights_input_hidden[INPUT_NODES * HIDDEN_NODES];
    float h_weights_hidden_output[HIDDEN_NODES];
    float h_bias_hidden[HIDDEN_NODES];
    float h_bias_output = 0.1f;
    float h_output;

    // Random init (replace with deterministic if needed)
    for (int i = 0; i < INPUT_NODES * HIDDEN_NODES; ++i)
        h_weights_input_hidden[i] = static_cast<float>(rand()) / RAND_MAX - 0.5f;
    for (int i = 0; i < HIDDEN_NODES; ++i) {
        h_weights_hidden_output[i] = static_cast<float>(rand()) / RAND_MAX - 0.5f;
        h_bias_hidden[i] = static_cast<float>(rand()) / RAND_MAX - 0.5f;
    }

    float *d_input, *d_weights_input_hidden, *d_weights_hidden_output;
    float *d_bias_hidden, *d_bias_output, *d_output;

    cudaMalloc(&d_input, sizeof(float) * INPUT_NODES);
    cudaMalloc(&d_weights_input_hidden, sizeof(float) * INPUT_NODES * HIDDEN_NODES);
    cudaMalloc(&d_weights_hidden_output, sizeof(float) * HIDDEN_NODES);
    cudaMalloc(&d_bias_hidden, sizeof(float) * HIDDEN_NODES);
    cudaMalloc(&d_bias_output, sizeof(float));
    cudaMalloc(&d_output, sizeof(float));

    cudaMemcpy(d_input, h_input, sizeof(float) * INPUT_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_weights_input_hidden, h_weights_input_hidden, sizeof(float) * INPUT_NODES * HIDDEN_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_weights_hidden_output, h_weights_hidden_output, sizeof(float) * HIDDEN_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_bias_hidden, h_bias_hidden, sizeof(float) * HIDDEN_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_bias_output, &h_bias_output, sizeof(float), cudaMemcpyHostToDevice);

    forward_pass_kernel<<<1, HIDDEN_NODES>>>(d_input, d_weights_input_hidden, d_bias_hidden,
                                             d_weights_hidden_output, d_bias_output, d_output);

    cudaMemcpy(&h_output, d_output, sizeof(float), cudaMemcpyDeviceToHost);

    std::cout << "Output: " << h_output << std::endl;

    cudaFree(d_input);
    cudaFree(d_weights_input_hidden);
    cudaFree(d_weights_hidden_output);
    cudaFree(d_bias_hidden);
    cudaFree(d_bias_output);
    cudaFree(d_output);

    return 0;
}
```

This is nice, but we don't want a sigmoid activation function. Let's use an ReLU instead so that we can use a more realistic and simpler
activation function. We want this code to be as compact as we can get it.

"Lets use a ReLU function for our activation function"

Which produced the following code snippet from ChatGPT

```c++
#include <iostream>
#include <cstdlib>
#include <cmath>

#define INPUT_NODES 4
#define HIDDEN_NODES 5
#define OUTPUT_NODES 1

// ReLU Activation Function
__device__ float relu(float x) {
    return x > 0.0f ? x : 0.0f;
}

// CUDA Kernel for Forward Pass with ReLU
__global__ void forward_pass_kernel(
    float *input,
    float *weights_input_hidden,
    float *bias_hidden,
    float *weights_hidden_output,
    float *bias_output,
    float *output
) {
    __shared__ float hidden_activations[HIDDEN_NODES];
    int tid = threadIdx.x;

    // Compute Hidden Layer Neuron Activations
    if (tid < HIDDEN_NODES) {
        float sum = 0.0f;
        for (int i = 0; i < INPUT_NODES; ++i) {
            sum += input[i] * weights_input_hidden[tid * INPUT_NODES + i];
        }
        sum += bias_hidden[tid];
        hidden_activations[tid] = relu(sum);
    }

    __syncthreads();

    // Compute Output Neuron (Only one thread)
    if (tid == 0) {
        float sum = 0.0f;
        for (int i = 0; i < HIDDEN_NODES; ++i) {
            sum += hidden_activations[i] * weights_hidden_output[i];
        }
        sum += *bias_output;
        *output = relu(sum);  // Optional: apply activation here, or leave linear
    }
}

int main() {
    float h_input[INPUT_NODES] = {0.5f, 0.1f, 0.3f, 0.9f};
    float h_weights_input_hidden[INPUT_NODES * HIDDEN_NODES];
    float h_weights_hidden_output[HIDDEN_NODES];
    float h_bias_hidden[HIDDEN_NODES];
    float h_bias_output = 0.1f;
    float h_output;

    // Initialize weights and biases with random values
    for (int i = 0; i < INPUT_NODES * HIDDEN_NODES; ++i)
        h_weights_input_hidden[i] = static_cast<float>(rand()) / RAND_MAX - 0.5f;
    for (int i = 0; i < HIDDEN_NODES; ++i) {
        h_weights_hidden_output[i] = static_cast<float>(rand()) / RAND_MAX - 0.5f;
        h_bias_hidden[i] = static_cast<float>(rand()) / RAND_MAX - 0.5f;
    }

    float *d_input, *d_weights_input_hidden, *d_weights_hidden_output;
    float *d_bias_hidden, *d_bias_output, *d_output;

    cudaMalloc(&d_input, sizeof(float) * INPUT_NODES);
    cudaMalloc(&d_weights_input_hidden, sizeof(float) * INPUT_NODES * HIDDEN_NODES);
    cudaMalloc(&d_weights_hidden_output, sizeof(float) * HIDDEN_NODES);
    cudaMalloc(&d_bias_hidden, sizeof(float) * HIDDEN_NODES);
    cudaMalloc(&d_bias_output, sizeof(float));
    cudaMalloc(&d_output, sizeof(float));

    cudaMemcpy(d_input, h_input, sizeof(float) * INPUT_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_weights_input_hidden, h_weights_input_hidden, sizeof(float) * INPUT_NODES * HIDDEN_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_weights_hidden_output, h_weights_hidden_output, sizeof(float) * HIDDEN_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_bias_hidden, h_bias_hidden, sizeof(float) * HIDDEN_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_bias_output, &h_bias_output, sizeof(float), cudaMemcpyHostToDevice);

    forward_pass_kernel<<<1, HIDDEN_NODES>>>(d_input, d_weights_input_hidden, d_bias_hidden,
                                             d_weights_hidden_output, d_bias_output, d_output);

    cudaMemcpy(&h_output, d_output, sizeof(float), cudaMemcpyDeviceToHost);

    std::cout << "Output: " << h_output << std::endl;

    cudaFree(d_input);
    cudaFree(d_weights_input_hidden);
    cudaFree(d_weights_hidden_output);
    cudaFree(d_bias_hidden);
    cudaFree(d_bias_output);
    cudaFree(d_output);

    return 0;
}
```
Now we have code which is great! But I am not an expert in this area, I am still learning and it would good to be able to understand the thing
I am asking the system to build for me. Just running it without analysis won't help at all. So let us ask ChatGPT about this.

"Explain this code to me please"

This actually led to a really nice and detailed explanation of what the system does, giving us a clear understanding. It helped break down the major 
parts and how it works. I would like to give some detailed screenshots of some of the key explanations that helped expand for me the knowledge of 
this code. I will not share all as it was pretty detailed, but it is a great reminder to ask your model to explain things to you and verify it (I used
Christofs notes to verify if I thought this was doing what I expected).

![Forward Pass Kernel](https://github.com/user-attachments/assets/3d05f512-69ed-4816-96e7-9cfef2534aa4)
![Hidden Layer Computation](https://github.com/user-attachments/assets/894b6414-adc8-4839-9356-a2b15f61d69c)
![Simple Device Explanation](https://github.com/user-attachments/assets/565786d0-ef14-42e9-b78e-886c483e1fe5)

This is great, but not code we want to push to the repo or actually run for our analysis. So lets ask for that instead!

"Lets benchmark every single thing going on and the time it takes. I want it to be for everything like we did in the past, malloc time, data transfer, free time, kernel computation, and total computation time please."

This query produced the following results (it seems that ChatGPT does have some memory of previous conversations we've had).

```c++
#include <iostream>
#include <cstdlib>
#include <cmath>
#include <chrono>

#define INPUT_NODES 4
#define HIDDEN_NODES 5
#define OUTPUT_NODES 1

__device__ float relu(float x) {
    return x > 0.0f ? x : 0.0f;
}

__global__ void forward_pass_kernel(
    float *input,
    float *weights_input_hidden,
    float *bias_hidden,
    float *weights_hidden_output,
    float *bias_output,
    float *output
) {
    __shared__ float hidden_activations[HIDDEN_NODES];
    int tid = threadIdx.x;

    if (tid < HIDDEN_NODES) {
        float sum = 0.0f;
        for (int i = 0; i < INPUT_NODES; ++i) {
            sum += input[i] * weights_input_hidden[tid * INPUT_NODES + i];
        }
        sum += bias_hidden[tid];
        hidden_activations[tid] = relu(sum);
    }

    __syncthreads();

    if (tid == 0) {
        float sum = 0.0f;
        for (int i = 0; i < HIDDEN_NODES; ++i) {
            sum += hidden_activations[i] * weights_hidden_output[i];
        }
        sum += *bias_output;
        *output = relu(sum);
    }
}

int main() {
    using clock = std::chrono::high_resolution_clock;
    auto total_start = clock::now();

    float h_input[INPUT_NODES] = {0.5f, 0.1f, 0.3f, 0.9f};
    float h_weights_input_hidden[INPUT_NODES * HIDDEN_NODES];
    float h_weights_hidden_output[HIDDEN_NODES];
    float h_bias_hidden[HIDDEN_NODES];
    float h_bias_output = 0.1f;
    float h_output;

    for (int i = 0; i < INPUT_NODES * HIDDEN_NODES; ++i)
        h_weights_input_hidden[i] = static_cast<float>(rand()) / RAND_MAX - 0.5f;
    for (int i = 0; i < HIDDEN_NODES; ++i) {
        h_weights_hidden_output[i] = static_cast<float>(rand()) / RAND_MAX - 0.5f;
        h_bias_hidden[i] = static_cast<float>(rand()) / RAND_MAX - 0.5f;
    }

    cudaEvent_t start, stop;
    float malloc_ms = 0, h2d_ms = 0, kernel_ms = 0, d2h_ms = 0, free_ms = 0;
    cudaEventCreate(&start);
    cudaEventCreate(&stop);

    float *d_input, *d_weights_input_hidden, *d_weights_hidden_output;
    float *d_bias_hidden, *d_bias_output, *d_output;

    // -------------------------- MALLOC -------------------------
    cudaEventRecord(start);
    cudaMalloc(&d_input, sizeof(float) * INPUT_NODES);
    cudaMalloc(&d_weights_input_hidden, sizeof(float) * INPUT_NODES * HIDDEN_NODES);
    cudaMalloc(&d_weights_hidden_output, sizeof(float) * HIDDEN_NODES);
    cudaMalloc(&d_bias_hidden, sizeof(float) * HIDDEN_NODES);
    cudaMalloc(&d_bias_output, sizeof(float));
    cudaMalloc(&d_output, sizeof(float));
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&malloc_ms, start, stop);

    // ---------------------- H2D COPY ---------------------------
    cudaEventRecord(start);
    cudaMemcpy(d_input, h_input, sizeof(float) * INPUT_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_weights_input_hidden, h_weights_input_hidden, sizeof(float) * INPUT_NODES * HIDDEN_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_weights_hidden_output, h_weights_hidden_output, sizeof(float) * HIDDEN_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_bias_hidden, h_bias_hidden, sizeof(float) * HIDDEN_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_bias_output, &h_bias_output, sizeof(float), cudaMemcpyHostToDevice);
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&h2d_ms, start, stop);

    // ---------------------- KERNEL -----------------------------
    cudaEventRecord(start);
    forward_pass_kernel<<<1, HIDDEN_NODES>>>(d_input, d_weights_input_hidden, d_bias_hidden,
                                             d_weights_hidden_output, d_bias_output, d_output);
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&kernel_ms, start, stop);

    // ---------------------- D2H COPY ---------------------------
    cudaEventRecord(start);
    cudaMemcpy(&h_output, d_output, sizeof(float), cudaMemcpyDeviceToHost);
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&d2h_ms, start, stop);

    // ---------------------- FREE -------------------------------
    cudaEventRecord(start);
    cudaFree(d_input);
    cudaFree(d_weights_input_hidden);
    cudaFree(d_weights_hidden_output);
    cudaFree(d_bias_hidden);
    cudaFree(d_bias_output);
    cudaFree(d_output);
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&free_ms, start, stop);

    auto total_end = clock::now();
    double total_time = std::chrono::duration<double, std::milli>(total_end - total_start).count();

    // ---------------------- REPORT -----------------------------
    std::cout << "MLP Output: " << h_output << "\n\n";
    std::cout << "==== Timing Breakdown (ms) ====\n";
    std::cout << "Memory Allocation     : " << malloc_ms << " ms\n";
    std::cout << "Host to Device Copy   : " << h2d_ms << " ms\n";
    std::cout << "Kernel Execution      : " << kernel_ms << " ms\n";
    std::cout << "Device to Host Copy   : " << d2h_ms << " ms\n";
    std::cout << "Device Memory Free    : " << free_ms << " ms\n";
    std::cout << "------------------------------\n";
    std::cout << "Total Execution Time  : " << total_time << " ms\n";

    cudaEventDestroy(start);
    cudaEventDestroy(stop);

    return 0;
}
```
So we now have CUDA code that can run and store our results, but we will want to graph this because visualizing data is what we are here for!

"Yes lets log this and visualize as a stacked bar graph, make sure the y-axis is log please."

This gave a response to how we could do it, but I wanted the full CUDA and python code to do what I needed. So another prompt to get the running
code we want to be able to analyze the system and get the results (merely asking for the full code snippets) we now have code we can run!

```c++
#include <iostream>
#include <cstdlib>
#include <cmath>
#include <chrono>
#include <fstream>
#include <iomanip>

#define INPUT_NODES 4
#define HIDDEN_NODES 5
#define OUTPUT_NODES 1

__device__ float relu(float x) {
    return x > 0.0f ? x : 0.0f;
}

__global__ void forward_pass_kernel(
    float *input,
    float *weights_input_hidden,
    float *bias_hidden,
    float *weights_hidden_output,
    float *bias_output,
    float *output
) {
    __shared__ float hidden_activations[HIDDEN_NODES];
    int tid = threadIdx.x;

    if (tid < HIDDEN_NODES) {
        float sum = 0.0f;
        for (int i = 0; i < INPUT_NODES; ++i) {
            sum += input[i] * weights_input_hidden[tid * INPUT_NODES + i];
        }
        sum += bias_hidden[tid];
        hidden_activations[tid] = relu(sum);
    }

    __syncthreads();

    if (tid == 0) {
        float sum = 0.0f;
        for (int i = 0; i < HIDDEN_NODES; ++i) {
            sum += hidden_activations[i] * weights_hidden_output[i];
        }
        sum += *bias_output;
        *output = relu(sum);
    }
}

int main() {
    using clock = std::chrono::high_resolution_clock;
    auto total_start = clock::now();

    float h_input[INPUT_NODES] = {0.5f, 0.1f, 0.3f, 0.9f};
    float h_weights_input_hidden[INPUT_NODES * HIDDEN_NODES];
    float h_weights_hidden_output[HIDDEN_NODES];
    float h_bias_hidden[HIDDEN_NODES];
    float h_bias_output = 0.1f;
    float h_output;

    // Random weights/biases
    for (int i = 0; i < INPUT_NODES * HIDDEN_NODES; ++i)
        h_weights_input_hidden[i] = static_cast<float>(rand()) / RAND_MAX - 0.5f;
    for (int i = 0; i < HIDDEN_NODES; ++i) {
        h_weights_hidden_output[i] = static_cast<float>(rand()) / RAND_MAX - 0.5f;
        h_bias_hidden[i] = static_cast<float>(rand()) / RAND_MAX - 0.5f;
    }

    cudaEvent_t start, stop;
    float malloc_ms = 0, h2d_ms = 0, kernel_ms = 0, d2h_ms = 0, free_ms = 0;
    cudaEventCreate(&start);
    cudaEventCreate(&stop);

    float *d_input, *d_weights_input_hidden, *d_weights_hidden_output;
    float *d_bias_hidden, *d_bias_output, *d_output;

    // ------------------ MALLOC ------------------
    cudaEventRecord(start);
    cudaMalloc(&d_input, sizeof(float) * INPUT_NODES);
    cudaMalloc(&d_weights_input_hidden, sizeof(float) * INPUT_NODES * HIDDEN_NODES);
    cudaMalloc(&d_weights_hidden_output, sizeof(float) * HIDDEN_NODES);
    cudaMalloc(&d_bias_hidden, sizeof(float) * HIDDEN_NODES);
    cudaMalloc(&d_bias_output, sizeof(float));
    cudaMalloc(&d_output, sizeof(float));
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&malloc_ms, start, stop);

    // ------------------ H2D COPY ------------------
    cudaEventRecord(start);
    cudaMemcpy(d_input, h_input, sizeof(float) * INPUT_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_weights_input_hidden, h_weights_input_hidden, sizeof(float) * INPUT_NODES * HIDDEN_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_weights_hidden_output, h_weights_hidden_output, sizeof(float) * HIDDEN_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_bias_hidden, h_bias_hidden, sizeof(float) * HIDDEN_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_bias_output, &h_bias_output, sizeof(float), cudaMemcpyHostToDevice);
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&h2d_ms, start, stop);

    // ------------------ KERNEL ------------------
    cudaEventRecord(start);
    forward_pass_kernel<<<1, HIDDEN_NODES>>>(d_input, d_weights_input_hidden, d_bias_hidden,
                                             d_weights_hidden_output, d_bias_output, d_output);
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&kernel_ms, start, stop);

    // ------------------ D2H COPY ------------------
    cudaEventRecord(start);
    cudaMemcpy(&h_output, d_output, sizeof(float), cudaMemcpyDeviceToHost);
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&d2h_ms, start, stop);

    // ------------------ FREE ------------------
    cudaEventRecord(start);
    cudaFree(d_input);
    cudaFree(d_weights_input_hidden);
    cudaFree(d_weights_hidden_output);
    cudaFree(d_bias_hidden);
    cudaFree(d_bias_output);
    cudaFree(d_output);
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&free_ms, start, stop);

    auto total_end = clock::now();
    double total_time = std::chrono::duration<double, std::milli>(total_end - total_start).count();

    // ------------------ OUTPUT ------------------
    std::cout << "MLP Output: " << h_output << "\n\n";
    std::cout << "==== Timing Breakdown (ms) ====\n";
    std::cout << "Memory Allocation     : " << malloc_ms << " ms\n";
    std::cout << "Host to Device Copy   : " << h2d_ms << " ms\n";
    std::cout << "Kernel Execution      : " << kernel_ms << " ms\n";
    std::cout << "Device to Host Copy   : " << d2h_ms << " ms\n";
    std::cout << "Device Memory Free    : " << free_ms << " ms\n";
    std::cout << "------------------------------\n";
    std::cout << "Total Execution Time  : " << total_time << " ms\n";

    // ------------------ CSV LOG ------------------
    std::ofstream csv("mlp_timing_log.csv", std::ios::out);
    csv << "Malloc,H2D,Kernel,D2H,Free,Total\n";
    csv << std::fixed << std::setprecision(6)
        << malloc_ms << ","
        << h2d_ms << ","
        << kernel_ms << ","
        << d2h_ms << ","
        << free_ms << ","
        << total_time << "\n";
    csv.close();

    cudaEventDestroy(start);
    cudaEventDestroy(stop);

    return 0;
}
```

We have CUDA code that can now run and create a CSV. But a single run isn't going to do much for us, so what should we do with that instead? Well,
lets run batches! This way when we do eventually get our plotter, we can then create data and information that will help us have a little less noise
for how our SAXPY is doing.

"Lets add batching and run this in batches"

And this gave us the following results:

```c++
#include <iostream>
#include <cstdlib>
#include <cmath>
#include <chrono>
#include <fstream>
#include <iomanip>

#define INPUT_NODES 4
#define HIDDEN_NODES 5
#define OUTPUT_NODES 1
#define BATCH_SIZE 16  // You can scale this up

__device__ float relu(float x) {
    return x > 0.0f ? x : 0.0f;
}

__global__ void forward_pass_kernel(
    float *inputs,   // [BATCH_SIZE][INPUT_NODES]
    float *weights_input_hidden,
    float *bias_hidden,
    float *weights_hidden_output,
    float *bias_output,
    float *outputs   // [BATCH_SIZE]
) {
    int batch_idx = blockIdx.x;
    int tid = threadIdx.x;

    __shared__ float hidden_activations[HIDDEN_NODES];

    float *input = &inputs[batch_idx * INPUT_NODES];
    float *output = &outputs[batch_idx];

    if (tid < HIDDEN_NODES) {
        float sum = 0.0f;
        for (int i = 0; i < INPUT_NODES; ++i) {
            sum += input[i] * weights_input_hidden[tid * INPUT_NODES + i];
        }
        sum += bias_hidden[tid];
        hidden_activations[tid] = relu(sum);
    }

    __syncthreads();

    if (tid == 0) {
        float sum = 0.0f;
        for (int i = 0; i < HIDDEN_NODES; ++i) {
            sum += hidden_activations[i] * weights_hidden_output[i];
        }
        sum += *bias_output;
        *output = relu(sum);
    }
}

int main() {
    using clock = std::chrono::high_resolution_clock;
    auto total_start = clock::now();

    float h_inputs[BATCH_SIZE * INPUT_NODES];
    float h_outputs[BATCH_SIZE];
    float h_weights_input_hidden[INPUT_NODES * HIDDEN_NODES];
    float h_weights_hidden_output[HIDDEN_NODES];
    float h_bias_hidden[HIDDEN_NODES];
    float h_bias_output = 0.1f;

    for (int i = 0; i < BATCH_SIZE * INPUT_NODES; ++i)
        h_inputs[i] = static_cast<float>(rand()) / RAND_MAX;

    for (int i = 0; i < INPUT_NODES * HIDDEN_NODES; ++i)
        h_weights_input_hidden[i] = static_cast<float>(rand()) / RAND_MAX - 0.5f;
    for (int i = 0; i < HIDDEN_NODES; ++i) {
        h_weights_hidden_output[i] = static_cast<float>(rand()) / RAND_MAX - 0.5f;
        h_bias_hidden[i] = static_cast<float>(rand()) / RAND_MAX - 0.5f;
    }

    // CUDA timing
    cudaEvent_t start, stop;
    float malloc_ms = 0, h2d_ms = 0, kernel_ms = 0, d2h_ms = 0, free_ms = 0;
    cudaEventCreate(&start);
    cudaEventCreate(&stop);

    float *d_inputs, *d_outputs;
    float *d_weights_input_hidden, *d_weights_hidden_output;
    float *d_bias_hidden, *d_bias_output;

    // -------- MALLOC ----------
    cudaEventRecord(start);
    cudaMalloc(&d_inputs, sizeof(float) * INPUT_NODES * BATCH_SIZE);
    cudaMalloc(&d_outputs, sizeof(float) * BATCH_SIZE);
    cudaMalloc(&d_weights_input_hidden, sizeof(float) * INPUT_NODES * HIDDEN_NODES);
    cudaMalloc(&d_weights_hidden_output, sizeof(float) * HIDDEN_NODES);
    cudaMalloc(&d_bias_hidden, sizeof(float) * HIDDEN_NODES);
    cudaMalloc(&d_bias_output, sizeof(float));
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&malloc_ms, start, stop);

    // -------- HOST TO DEVICE ----------
    cudaEventRecord(start);
    cudaMemcpy(d_inputs, h_inputs, sizeof(float) * INPUT_NODES * BATCH_SIZE, cudaMemcpyHostToDevice);
    cudaMemcpy(d_weights_input_hidden, h_weights_input_hidden, sizeof(float) * INPUT_NODES * HIDDEN_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_weights_hidden_output, h_weights_hidden_output, sizeof(float) * HIDDEN_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_bias_hidden, h_bias_hidden, sizeof(float) * HIDDEN_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_bias_output, &h_bias_output, sizeof(float), cudaMemcpyHostToDevice);
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&h2d_ms, start, stop);

    // -------- KERNEL ----------
    cudaEventRecord(start);
    forward_pass_kernel<<<BATCH_SIZE, HIDDEN_NODES>>>(
        d_inputs, d_weights_input_hidden, d_bias_hidden,
        d_weights_hidden_output, d_bias_output, d_outputs);
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&kernel_ms, start, stop);

    // -------- DEVICE TO HOST ----------
    cudaEventRecord(start);
    cudaMemcpy(h_outputs, d_outputs, sizeof(float) * BATCH_SIZE, cudaMemcpyDeviceToHost);
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&d2h_ms, start, stop);

    // -------- FREE ----------
    cudaEventRecord(start);
    cudaFree(d_inputs);
    cudaFree(d_outputs);
    cudaFree(d_weights_input_hidden);
    cudaFree(d_weights_hidden_output);
    cudaFree(d_bias_hidden);
    cudaFree(d_bias_output);
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&free_ms, start, stop);

    auto total_end = clock::now();
    double total_time = std::chrono::duration<double, std::milli>(total_end - total_start).count();

    // -------- PRINT RESULTS ----------
    std::cout << "MLP Output [first 5 values]: ";
    for (int i = 0; i < std::min(5, BATCH_SIZE); ++i)
        std::cout << h_outputs[i] << " ";
    std::cout << "\n\n==== Timing Breakdown (ms) ====\n";
    std::cout << "Memory Allocation     : " << malloc_ms << " ms\n";
    std::cout << "Host to Device Copy   : " << h2d_ms << " ms\n";
    std::cout << "Kernel Execution      : " << kernel_ms << " ms\n";
    std::cout << "Device to Host Copy   : " << d2h_ms << " ms\n";
    std::cout << "Device Memory Free    : " << free_ms << " ms\n";
    std::cout << "------------------------------\n";
    std::cout << "Total Execution Time  : " << total_time << " ms\n";

    // -------- CSV OUTPUT ----------
    std::ofstream csv("mlp_timing_log.csv", std::ios::out);
    csv << "Batch,Malloc,H2D,Kernel,D2H,Free,Total\n";
    csv << BATCH_SIZE << ","
        << std::fixed << std::setprecision(6)
        << malloc_ms << ","
        << h2d_ms << ","
        << kernel_ms << ","
        << d2h_ms << ","
        << free_ms << ","
        << total_time << "\n";
    csv.close();

    cudaEventDestroy(start);
    cudaEventDestroy(stop);

    return 0;
}
```

Okay, this gives us batches to run for our CUDA code, so lets update our plotter now to plot this (my ChatGPT got rid of the discussion for the
original plotter do to a memory issue so excuse the plotter now).

"Lets add a plotter to this now so we can handle batches"

```python
import matplotlib.pyplot as plt
import pandas as pd
import numpy as np

# Load timing log
df = pd.read_csv("mlp_timing_log.csv")

# Columns to stack (excluding total)
timing_cols = ['Malloc', 'H2D', 'Kernel', 'D2H', 'Free']
colors = ['#1f77b4', '#ff7f0e', '#2ca02c', '#d62728', '#9467bd']

# Create base figure
fig, ax = plt.subplots(figsize=(10, 6))

batch_labels = df['Batch'].astype(str).tolist()
bottom = np.zeros(len(df))

# Plot each timing component as a layer
for i, col in enumerate(timing_cols):
    ax.bar(batch_labels, df[col], label=col, bottom=bottom, color=colors[i])
    bottom += df[col]

# Format
ax.set_yscale('log')
ax.set_xlabel("Batch Size")
ax.set_ylabel("Time (ms, log scale)")
ax.set_title("MLP CUDA Timing Breakdown by Batch Size (Stacked Log Bar)")
ax.legend(title="Component", loc="upper left")
plt.tight_layout()
plt.savefig("mlp_batch_timing_plot.png")
plt.show()
```

Okay, we have a plotter and CUDA code now! Lets run it and see what we get!

![First Plot](https://github.com/user-attachments/assets/41356226-b52a-46a9-8e2e-9d7bdb523264)

Oh boy! That isn't correct! So we show it to ChatGPT and say "This doesn't look correct."

And behold, ChatGPT agrees. 
![Response](https://github.com/user-attachments/assets/bedd506a-d951-4cc9-800a-4fa7a79c1726)

ChatGPT offers 4 different solutions that can update and fix the issue we are seeing as we run our code. These are updating the batch size,
running more batches, fixing the CSV by appending, and update the CSV. So lets do that!

"Please update the CUDA code with these fixes"

```c++
#include <iostream>
#include <fstream>
#include <iomanip>
#include <cstdlib>
#include <cmath>
#include <chrono>
#include <sys/stat.h>

#define INPUT_NODES 4
#define HIDDEN_NODES 5
#define OUTPUT_NODES 1
#define BATCH_SIZE 16  // <== change this value for each run

__device__ float relu(float x) {
    return x > 0.0f ? x : 0.0f;
}

__global__ void forward_pass_kernel(
    float *inputs,   // [BATCH_SIZE][INPUT_NODES]
    float *weights_input_hidden,
    float *bias_hidden,
    float *weights_hidden_output,
    float *bias_output,
    float *outputs   // [BATCH_SIZE]
) {
    int batch_idx = blockIdx.x;
    int tid = threadIdx.x;

    __shared__ float hidden_activations[HIDDEN_NODES];

    float *input = &inputs[batch_idx * INPUT_NODES];
    float *output = &outputs[batch_idx];

    if (tid < HIDDEN_NODES) {
        float sum = 0.0f;
        for (int i = 0; i < INPUT_NODES; ++i)
            sum += input[i] * weights_input_hidden[tid * INPUT_NODES + i];
        sum += bias_hidden[tid];
        hidden_activations[tid] = relu(sum);
    }

    __syncthreads();

    if (tid == 0) {
        float sum = 0.0f;
        for (int i = 0; i < HIDDEN_NODES; ++i)
            sum += hidden_activations[i] * weights_hidden_output[i];
        sum += *bias_output;
        *output = relu(sum);
    }
}

bool file_exists(const std::string& name) {
    struct stat buffer;
    return (stat(name.c_str(), &buffer) == 0);
}

int main() {
    using clock = std::chrono::high_resolution_clock;
    auto total_start = clock::now();

    float h_inputs[BATCH_SIZE * INPUT_NODES];
    float h_outputs[BATCH_SIZE];
    float h_weights_input_hidden[INPUT_NODES * HIDDEN_NODES];
    float h_weights_hidden_output[HIDDEN_NODES];
    float h_bias_hidden[HIDDEN_NODES];
    float h_bias_output = 0.1f;

    for (int i = 0; i < BATCH_SIZE * INPUT_NODES; ++i)
        h_inputs[i] = static_cast<float>(rand()) / RAND_MAX;

    for (int i = 0; i < INPUT_NODES * HIDDEN_NODES; ++i)
        h_weights_input_hidden[i] = static_cast<float>(rand()) / RAND_MAX - 0.5f;
    for (int i = 0; i < HIDDEN_NODES; ++i) {
        h_weights_hidden_output[i] = static_cast<float>(rand()) / RAND_MAX - 0.5f;
        h_bias_hidden[i] = static_cast<float>(rand()) / RAND_MAX - 0.5f;
    }

    cudaEvent_t start, stop;
    float malloc_ms = 0, h2d_ms = 0, kernel_ms = 0, d2h_ms = 0, free_ms = 0;
    cudaEventCreate(&start);
    cudaEventCreate(&stop);

    float *d_inputs, *d_outputs;
    float *d_weights_input_hidden, *d_weights_hidden_output;
    float *d_bias_hidden, *d_bias_output;

    // -------- MALLOC ----------
    cudaEventRecord(start);
    cudaMalloc(&d_inputs, sizeof(float) * INPUT_NODES * BATCH_SIZE);
    cudaMalloc(&d_outputs, sizeof(float) * BATCH_SIZE);
    cudaMalloc(&d_weights_input_hidden, sizeof(float) * INPUT_NODES * HIDDEN_NODES);
    cudaMalloc(&d_weights_hidden_output, sizeof(float) * HIDDEN_NODES);
    cudaMalloc(&d_bias_hidden, sizeof(float) * HIDDEN_NODES);
    cudaMalloc(&d_bias_output, sizeof(float));
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&malloc_ms, start, stop);

    // -------- HOST TO DEVICE ----------
    cudaEventRecord(start);
    cudaMemcpy(d_inputs, h_inputs, sizeof(float) * INPUT_NODES * BATCH_SIZE, cudaMemcpyHostToDevice);
    cudaMemcpy(d_weights_input_hidden, h_weights_input_hidden, sizeof(float) * INPUT_NODES * HIDDEN_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_weights_hidden_output, h_weights_hidden_output, sizeof(float) * HIDDEN_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_bias_hidden, h_bias_hidden, sizeof(float) * HIDDEN_NODES, cudaMemcpyHostToDevice);
    cudaMemcpy(d_bias_output, &h_bias_output, sizeof(float), cudaMemcpyHostToDevice);
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&h2d_ms, start, stop);

    // -------- KERNEL ----------
    cudaEventRecord(start);
    forward_pass_kernel<<<BATCH_SIZE, HIDDEN_NODES>>>(
        d_inputs, d_weights_input_hidden, d_bias_hidden,
        d_weights_hidden_output, d_bias_output, d_outputs);
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&kernel_ms, start, stop);

    // -------- DEVICE TO HOST ----------
    cudaEventRecord(start);
    cudaMemcpy(h_outputs, d_outputs, sizeof(float) * BATCH_SIZE, cudaMemcpyDeviceToHost);
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&d2h_ms, start, stop);

    // -------- FREE ----------
    cudaEventRecord(start);
    cudaFree(d_inputs);
    cudaFree(d_outputs);
    cudaFree(d_weights_input_hidden);
    cudaFree(d_weights_hidden_output);
    cudaFree(d_bias_hidden);
    cudaFree(d_bias_output);
    cudaEventRecord(stop);
    cudaEventSynchronize(stop);
    cudaEventElapsedTime(&free_ms, start, stop);

    auto total_end = clock::now();
    double total_time = std::chrono::duration<double, std::milli>(total_end - total_start).count();

    std::cout << "MLP Output [first 5 values]: ";
    for (int i = 0; i < std::min(5, BATCH_SIZE); ++i)
        std::cout << h_outputs[i] << " ";
    std::cout << "\n\n==== Timing Breakdown (ms) ====\n";
    std::cout << "Memory Allocation     : " << malloc_ms << " ms\n";
    std::cout << "Host to Device Copy   : " << h2d_ms << " ms\n";
    std::cout << "Kernel Execution      : " << kernel_ms << " ms\n";
    std::cout << "Device to Host Copy   : " << d2h_ms << " ms\n";
    std::cout << "Device Memory Free    : " << free_ms << " ms\n";
    std::cout << "------------------------------\n";
    std::cout << "Total Execution Time  : " << total_time << " ms\n";

    // -------- CSV APPEND ----------
    std::string filename = "mlp_timing_log.csv";
    bool exists = file_exists(filename);

    std::ofstream csv(filename, std::ios::app);
    if (!exists) {
        csv << "Batch,Malloc,H2D,Kernel,D2H,Free,Total\n";
    }
    csv << BATCH_SIZE << ","
        << std::fixed << std::setprecision(6)
        << malloc_ms << ","
        << h2d_ms << ","
        << kernel_ms << ","
        << d2h_ms << ","
        << free_ms << ","
        << total_time << "\n";
    csv.close();

    cudaEventDestroy(start);
    cudaEventDestroy(stop);

    return 0;
}
```

Okay, we have our updated CUDA code for our SAXPY but we don't want to run this a bunch of times so lets ask it for a bash script to do this
for us.

"Yes give me a bash script to do this too please"

Here is the bash script it gave us. I edited some values myself just based on the file names I was using compared to the LLM, but otherwise the
bones are accurate to what I was trying to do.

```bash
#!/bin/bash

# Batch sizes to test
BATCH_SIZES=(1 2 4 8 16 32 64)

# Path to source file
BASE_SRC="mlp_cuda_batched.cu"
TMP_SRC="mlp_tmp.cu"
EXE="mlp_cuda_batched"

# Clean old CSV
CSV="mlp_timing_log.csv"
rm -f "$CSV"

# Extract fixed parts of source code
PRE_DEFINE=$(awk '!/#define BATCH_SIZE/{print}' "$BASE_SRC")
POST_DEFINE=$(awk '/#define BATCH_SIZE/{getline; while(getline) print}' "$BASE_SRC")

# Loop over each batch size
for B in "${BATCH_SIZES[@]}"; do
    echo "Running for BATCH_SIZE=$B..."

    # Create temporary source with new batch size
    echo "$PRE_DEFINE" > "$TMP_SRC"
    echo "#define BATCH_SIZE $B" >> "$TMP_SRC"
    echo "$POST_DEFINE" >> "$TMP_SRC"

    # Compile and run
    nvcc -o "$EXE" "$TMP_SRC"
    ./"$EXE"
done

# Cleanup
rm -f "$TMP_SRC" "$EXE"

echo "Benchmarking complete. Results saved in $CSV"
```

But as we saw in other challenges I need a specific architecture to the bash script to run correctly on my machine. So we need to make sure
that it knows this.

"update the bash code to include the architecture sm\_75 please"

```bash
#!/bin/bash

# Batch sizes to test
BATCH_SIZES=(1 2 4 8 16 32 64)

# Path to source file
BASE_SRC="mlp_cuda_batched.cu"
TMP_SRC="mlp_tmp.cu"
EXE="mlp_cuda_batched"

# Clean previous CSV output
CSV="mlp_timing_log.csv"
rm -f "$CSV"

# Extract code sections before and after the #define BATCH_SIZE
PRE_DEFINE=$(awk '!/#define BATCH_SIZE/{print}' "$BASE_SRC")
POST_DEFINE=$(awk '/#define BATCH_SIZE/{getline; while(getline) print}' "$BASE_SRC")

# Loop over all batch sizes
for B in "${BATCH_SIZES[@]}"; do
    echo "Running for BATCH_SIZE=$B..."

    # Create modified temp source file
    echo "$PRE_DEFINE" > "$TMP_SRC"
    echo "#define BATCH_SIZE $B" >> "$TMP_SRC"
    echo "$POST_DEFINE" >> "$TMP_SRC"

    # Compile for architecture sm_75
    nvcc -o "$EXE" "$TMP_SRC" -gencode arch=compute_75,code=sm_75

    # Run the executable
    ./"$EXE"
done

# Cleanup
rm -f "$TMP_SRC" "$EXE"

echo "✅ Benchmarking complete. Results saved in $CSV"
```

Again I adjusted some file names to handle the differences between my naming scheme and now lets go run this!
And it didn't work! Turns out I had forgot to fully edit some file names! So if you are doing this, in the future it is good to let the LLM know
exactly how you are naming your scripts OR to keep updating your script names similar to that to the LLM. Lets run it again after fixing my naming errors!

And we get this:
![Bash Error](https://github.com/user-attachments/assets/2d158f8d-7260-41af-ab76-02c3e62749dd)

So we show the error screenshot to the LLM and ask for a the fix. It turns out the batch size was incorrect so we get a new bash script that writes
it correctly to our CUDA code

```bash
#!/bin/bash

# Batch sizes to test
BATCH_SIZES=(1 2 4 8 16 32 64)

# CUDA source and output files
SRC="mlp_cuda_batched.cu"
EXE="mlp_cuda_batched"
CSV="mlp_timing_log.csv"

# Clean CSV file
rm -f "$CSV"

# Loop through batch sizes
for B in "${BATCH_SIZES[@]}"; do
    echo "Running for BATCH_SIZE=$B..."

    # Replace BATCH_SIZE in the CUDA file using sed
    sed "s/^#define BATCH_SIZE .*/#define BATCH_SIZE $B/" "$SRC" > tmp_$SRC

    # Compile with target GPU architecture (e.g., Turing sm_75)
    nvcc -o "$EXE" "tmp_$SRC" -gencode arch=compute_75,code=sm_75

    # Run the compiled binary
    ./"$EXE"
done

# Clean up
rm -f tmp_$SRC "$EXE"

echo "✅ Benchmarking complete. Results in $CSV"
```

And we get the graph we expect!

![CUDA MLP BATCH](https://github.com/sweeksBigBlue/AI_Hardware/blob/main/code/week5/ch16/mlp_cuda_batch.png)

I did do some editing and my repo only has the now expected working code but we did it! Let us repeat it now for Python!

"Awesome! That worked. Now, lets repeat our CUDA code with PyTorch!"

Following the same output as before it gave us a python script to do the same work we just did in CUDA! But it didn't give us a plotter! We will need to fix that. And lets actually get two scripts, one to plot the python results and one to plot the comparison of the two, because we always need two
different data visualization formats!

"Write me a plotter script to plot just the PyTorch and a second script to plot the difference in total time between the two please (the second one can be a simple line graph)"

And wala! We now have a python SAXPY with PyTorch and plotters to help us look at it individually and comparison of our results!

```python
import torch
import torch.nn as nn
import time
import csv
import os

# Device config
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

# MLP structure
INPUT_NODES = 4
HIDDEN_NODES = 5
OUTPUT_NODES = 1

# Batch sizes to test
BATCH_SIZES = [1, 2, 4, 8, 16, 32, 64]

# Output CSV file
CSV_FILE = "mlp_timing_log_pytorch.csv"
write_header = not os.path.exists(CSV_FILE)

# Simple Feedforward MLP Model
class MLP(nn.Module):
    def __init__(self):
        super(MLP, self).__init__()
        self.fc1 = nn.Linear(INPUT_NODES, HIDDEN_NODES)
        self.relu = nn.ReLU()
        self.fc2 = nn.Linear(HIDDEN_NODES, OUTPUT_NODES)

    def forward(self, x):
        out = self.fc1(x)
        out = self.relu(out)
        out = self.fc2(out)
        return out

# Benchmark loop
with open(CSV_FILE, 'a', newline='') as f:
    writer = csv.writer(f)
    if write_header:
        writer.writerow(["Batch", "Init", "H2D", "Forward", "D2H", "Total"])

    for batch_size in BATCH_SIZES:
        print(f"Running for batch size {batch_size}...")

        # Init model + inputs
        t0 = time.time()
        model = MLP().to(device)
        x_cpu = torch.rand(batch_size, INPUT_NODES)
        t1 = time.time()

        # Move to device
        x_gpu = x_cpu.to(device)
        t2 = time.time()

        # Forward pass
        with torch.no_grad():
            y_gpu = model(x_gpu)
        t3 = time.time()

        # Move output back to host
        y_cpu = y_gpu.cpu()
        t4 = time.time()

        t_init = (t1 - t0) * 1000
        t_h2d  = (t2 - t1) * 1000
        t_fwd  = (t3 - t2) * 1000
        t_d2h  = (t4 - t3) * 1000
        t_total = (t4 - t0) * 1000

        writer.writerow([batch_size, t_init, t_h2d, t_fwd, t_d2h, t_total])

        print(f"Output [first 5]: {y_cpu[:5].squeeze().tolist()}")
        print(f"Init: {t_init:.4f} ms, H2D: {t_h2d:.4f} ms, Forward: {t_fwd:.4f} ms, D2H: {t_d2h:.4f} ms, Total: {t_total:.4f} ms\n")
```

```python
import matplotlib.pyplot as plt
import pandas as pd
import numpy as np

# Load PyTorch CSV log
df = pd.read_csv("mlp_timing_log_pytorch.csv")

# Components to visualize
components = ['Init', 'H2D', 'Forward', 'D2H']
colors = ['#1f77b4', '#ff7f0e', '#2ca02c', '#d62728']

batch_labels = df['Batch'].astype(str).tolist()
bottom = np.zeros(len(df))

fig, ax = plt.subplots(figsize=(10, 6))

for i, comp in enumerate(components):
    ax.bar(batch_labels, df[comp], label=comp, bottom=bottom, color=colors[i])
    bottom += df[comp]

ax.set_yscale('log')
ax.set_xlabel("Batch Size")
ax.set_ylabel("Time (ms, log scale)")
ax.set_title("PyTorch MLP Timing Breakdown (Stacked Log Bar)")
ax.legend(title="Component", loc="upper left")
plt.tight_layout()
plt.savefig("pytorch_stacked_timing.png")
plt.show()
```

```python
import matplotlib.pyplot as plt
import pandas as pd

# Load both logs
df_cuda = pd.read_csv("mlp_timing_log.csv")
df_torch = pd.read_csv("mlp_timing_log_pytorch.csv")

# Merge on batch size (ensure sort for safety)
df_cuda = df_cuda.sort_values('Batch')
df_torch = df_torch.sort_values('Batch')

assert list(df_cuda['Batch']) == list(df_torch['Batch']), "Mismatch in batch sizes"

batch_sizes = df_cuda['Batch'].tolist()
delta = df_cuda['Total'] - df_torch['Total']

# Plot
plt.figure(figsize=(10, 5))
plt.plot(batch_sizes, delta, marker='o', linestyle='-', color='purple', label="CUDA - PyTorch (Total Time)")
plt.axhline(0, color='gray', linestyle='--', linewidth=0.5)
plt.xlabel("Batch Size")
plt.ylabel("Δ Time (ms)")
plt.title("Difference in Total Inference Time: CUDA vs PyTorch")
plt.grid(True)
plt.legend()
plt.tight_layout()
plt.savefig("cuda_vs_pytorch_delta.png")
plt.show()
```

Well lets see the results for the PyTorch plotter that we got.

![PyTorch SAXPY](https://github.com/sweeksBigBlue/AI_Hardware/blob/main/code/week5/ch16/pytorch_mlp.png)

That looks good and somewhat like we would expect. For lower batch numbers Python does a bad job of exploiting parallelism (as we'd expect) but as our
batch size grows we get better and better results and much better than the CUDA. Could we improve this? Most definitely. Can I improve this? Probably
not. With what we have seen from the challenges so far and what I've learned, I get the most out of my LLM when I really understand the topic. Something
like optimization is going to be much stronger with a strong background. So I'm going to skip that part for now. Lets see what the other plotter gave us!

![First PyTorch v Cuda](https://github.com/user-attachments/assets/a5089149-ddf7-43bd-bfdf-978d566fcec9)

Oh that is bad! And not what we should really expect to see! Okay, so lets give the image to ChatGPT and figure this out.

"\[media pointer="file-service://file-1RQg6ormD9UzG2pwi786fG"]
I don't really see a difference between the two, this seems wrong"

Our plotter shows PyTorch as slower, which is not really what our graph showed (well kind of) but doesn't seem correct. ChatGPT agrees as this seems off
and not exactly the results we should expect. So lets fix it somehow. ChatGPT suggest that our issue is we are not using the CUDA forward timing and
offers a fix, so lets take that. After asking for ChatGPT to fix that for us we get this:

```python
import torch
import torch.nn as nn
import time
import csv
import os

# Device config
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

# MLP structure
INPUT_NODES = 4
HIDDEN_NODES = 5
OUTPUT_NODES = 1

# Batch sizes to test
BATCH_SIZES = [1, 2, 4, 8, 16, 32, 64]

# Output CSV
CSV_FILE = "mlp_timing_log_pytorch.csv"
write_header = not os.path.exists(CSV_FILE)

# MLP Model
class MLP(nn.Module):
    def __init__(self):
        super(MLP, self).__init__()
        self.fc1 = nn.Linear(INPUT_NODES, HIDDEN_NODES)
        self.relu = nn.ReLU()
        self.fc2 = nn.Linear(HIDDEN_NODES, OUTPUT_NODES)

    def forward(self, x):
        out = self.fc1(x)
        out = self.relu(out)
        out = self.fc2(out)
        return out

# Run benchmarks
with open(CSV_FILE, 'a', newline='') as f:
    writer = csv.writer(f)
    if write_header:
        writer.writerow(["Batch", "Init", "H2D", "Forward", "D2H", "Total"])

    for batch_size in BATCH_SIZES:
        print(f"Running for batch size {batch_size}...")

        # --- Initialization time (CPU)
        t0 = time.time()
        model = MLP().to(device)
        x_cpu = torch.rand(batch_size, INPUT_NODES)
        t1 = time.time()

        # --- Host to Device
        x_gpu = x_cpu.to(device)
        t2 = time.time()

        # --- Forward pass (GPU event timing)
        starter = torch.cuda.Event(enable_timing=True)
        ender = torch.cuda.Event(enable_timing=True)
        starter.record()
        with torch.no_grad():
            y_gpu = model(x_gpu)
        ender.record()
        torch.cuda.synchronize()
        t_fwd = starter.elapsed_time(ender)  # ms

        # --- Device to Host
        t3 = time.time()
        y_cpu = y_gpu.cpu()
        t4 = time.time()

        # --- Host-side timings
        t_init = (t1 - t0) * 1000
        t_h2d  = (t2 - t1) * 1000
        t_d2h  = (t4 - t3) * 1000
        t_total = (t4 - t0) * 1000

        # --- CSV logging
        writer.writerow([batch_size, t_init, t_h2d, t_fwd, t_d2h, t_total])

        # --- Console output
        print(f"Output [first 5]: {y_cpu[:5].squeeze().tolist()}")
        print(f"Init: {t_init:.4f} ms, H2D: {t_h2d:.4f} ms, Forward: {t_fwd:.4f} ms, D2H: {t_d2h:.4f} ms, Total: {t_total:.4f} ms\n")
```

Great! Let us run it and compare results!

![2nd Pytorch vs CUDA](https://github.com/user-attachments/assets/9e546a75-07fd-448c-af97-15e31ca9deec)

That isn't what I want either, I want a comparison of two different points to be able to compare against. So I tell ChatGPT that what I am really looking
for is two plot points of comparison to see what the difference looks like, I would like to be able to compare that across points to get better
information on the difference so we need a new plotter. ChatGPT gives us the following with the graph!

```python
import matplotlib.pyplot as plt
import pandas as pd

# Load both timing logs
df_cuda = pd.read_csv("mlp_timing_log.csv")
df_torch = pd.read_csv("mlp_timing_log_pytorch.csv")

# Ensure batch sizes match
df_cuda = df_cuda.sort_values("Batch")
df_torch = df_torch.sort_values("Batch")
assert list(df_cuda["Batch"]) == list(df_torch["Batch"]), "Batch sizes do not match."

batch_sizes = df_cuda["Batch"].tolist()
total_cuda = df_cuda["Total"].tolist()
total_torch = df_torch["Total"].tolist()

# Plot total runtimes
plt.figure(figsize=(10, 6))
plt.plot(batch_sizes, total_cuda, marker='o', linestyle='-', color='blue', label="CUDA Total Time")
plt.plot(batch_sizes, total_torch, marker='s', linestyle='--', color='orange', label="PyTorch Total Time")

# Labels and legend
plt.xlabel("Batch Size")
plt.ylabel("Total Time (ms)")
plt.title("Total Inference Time vs Batch Size (CUDA vs PyTorch)")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.savefig("cuda_vs_pytorch_total_runtime.png")
plt.show()
```

![final Pytorch vs Cuda](https://github.com/sweeksBigBlue/AI_Hardware/blob/main/code/week5/ch16/cuda_pytorch_plot.png)

This looks like what I want! The scale is difficult and I'm not sure if I want to do a log axis. I could probably but that seems clunky. So for now
we will let this sit as is. But we need to consider this in the future. Now we see results I'd expect, that our CUDA is outperformed by the much more
diligent PyTorch code. Again, I don't think I can make this better, as I had to have my LLM explain it to me. I find the LLM is best at speeding up when
you really know your material. So it is interesting to look at, but for really good work I'd need to think about this more deeply.

# Week 7 Challenges

## Challenge 22

For this week we discussed the following [paper](https://www.nature.com/articles/s41586-024-08253-8) dealing with the future and challenges of 
Neuromorphic computing. For this blog I plan to discuss some questions that were given to us by Professor Christof. Before I jump into these questions
I would like to quickly discuss my take aways from the paper and what I believe the crux of the paper is.

### Paper Observations

For this paper I would say my biggest take away is that it is an excellent survey into where Neuromorphic computing is, where it wants to go, and what
the challenges will be to get there. This overview gives a good jumping off point of what is being used, what are the problems being faced, and where
the current research is going and what is needed to move to a viable product. This would allow someone unfamiliar (like myself) with the topic to have
a good jumping off points to go get more information on Neuromorphic computing and its applications/uses. I would not say this paper is overly technical
and not too wordy. You can quickly get ideas of the paper and it does a good job of simplifying the language for people not in the AI field.

The crux of this paper, for me, was how do we make Neuromorphic computing a real product with scaled interaction and its HW/SW interface. It seems the
authors here are focusing greatly on how they can make profits off this form of computing and advance it forward through the private sector. From the 
descriptions of the paper I don't take it being there yet, and think this might be a bit "cart before the horse" style reporting. Could it be feasible?
Sure. Should that be our current focus? I question it, and believe that we need better investigation. I'm not even fully sold by this paper that 
Neuromorphic computing fits into the current CMOS/Digital worlds paradigm. With all that said, let's move onto some more interesting questions that this
paper gives rise to!

(1) What challenge is the most important in the field and how can overcoming it change the field as we know it today?

I believe there are two answers for this. In terms of CMOS and modern computing I believe the big issue we must consider is resource aware computing as
I don't really see a path forward that isn't mixed-signal and requires quite intelligent systems to maneuver a fairly complex heterogenous structure that
needs resources to be maximized for its usage. In terms of beyond CMOS, I think reconfigurability will be the path forward. Having a "compute" system
that can reform itself based on the resource needs of the user will be how we are able to adapt so that we can remove those resources altogether
when unnecessary for a processing path.

If we can overcome these challenges I see our paradigm of computing completely changing. In the first case we will now have the capability for a 
compute platform to dynamically (more so than it does now) respond to the outside world. We will prioritize resources and processes as needed and based
on the overhead we can allow. This will make small scale (non-server) neuromorphic computing possible and expand us into the realm of robotics that
seems to be our real goal of AI computing. For the later, a reconfigurable system in a non-CMOS world would look like a real brain. It would allow us to
adaptively reconfigure to the needs of the process, so maybe we do not need the full neurological complexities of the human brain but instead subsets of
it that we can form based on the computing needs at the time (images, text, data, audio, etc) and allow us to create a single chip that has a large
amount of uses outside of the current single solutions this blog addresses (NeRF in my case).

(2) What specific technological or algorithmic breakthrough might trigger such a moment for neuromorphic computing? 
    What applications would become feasible with such a breakthrough?

I don't think there is a single algorithm that would breakthrough and trigger a movement in neuromorphic computing. If there was one I think it would
be related to SLAM or some other robotics algorithm that allowed robotics (does not have to be the Sci-fi version) to be more power and compute efficient
in their task (think assembly line or military applications). I think instead this will be a technological breakthrough, specifically in the device and
manufacturing domain. I don't see something like a GPU with mass parallelism to be exploited or a CMOS application that really solves this problem.
Instead, I see a certain device beyond CMOS that becomes capable and within scale of mass manufacturing to make neuromorphic compute possible. Similar
to the digital world being born from the manufacturing and chemical evolution to make transistors possible, I bet there is something beyond CMOS that
has shown promises in academia (graphite computing for example) that isn't currently possible with our modern manufacturing tools. Once those 3 meet
then I predict that this will lead to the explosion. I also don't see this happening in the USA but rather China or Singapore where advanced research is
going on and those countries are trying hard to move beyond CMOS technology.

I believe the application that would be most feasible and most interesting would be in the realm of robotics. This would allow us to greatly speed up
SLAM algorithms and others that would allow robotics to do work on manufacturing lines, in mines, and maybe even under water welders that could be
autonomous (unlikely) or human supervised with much more efficiency and lower cost. By driving down these costs we could make it possible for
greater robotics research that current algorithms for AI are just not feasible in a CMOS world.

(3) Come up with a proposal to address the gap between neuromorphic hardware and AI software that would allow for interoperability between different
architectures. 

So this question is extremely hard to address. I won't pretend to be an expert in this field or AI as a whole and therefore I believe my answer will
have many gaps in it that do not allow for me to answer this well, but will try my best. For this difference I think we need to start at the driver
level and come up with a common framework. Neuromorphic computing, now and in the future, does not look like traditional compute. There is no "C" for
neuromorphics. So how do we address that? Well, for the near term we can standardize a digital interface with clear protocol procedures and use C to
map those drivers to the correct "assembly". This means compilers and heavy compiler work. This means we need a standardized interface or a pseudo one
like the SPI protocol. What is the bus procedure for transferring data? Does it have a clock or used async handshaking? Will that data transfer be on a single line with a clock (one wire protocol) or will it be similar to I2C? Could it be a bus system like AXI4? How do we differentiate between a command and data? How will the command be forwarded back with data once processing is done?

Once the above questions are clarified, we can come up with a driver that can transfer data between our controller and the custom chip logic. I for one
would propose a bus system where packets are tagged and sent asynchronously. I would use an async handshake to maintain brain information and instead
response packets can have acks and time stamps. This means we would need a buffer to maintain this throughput and could have a back out timer. We can
code all of this in the driver, and even have a translation layer to a RISC-like assembly that our C-compiler can handle (I'd choose Clang).

Once we have established our driver code and compiler front/backends we can now create python C-libraries that wrap function calls around those driver
calls. Once we have those we can abstract that further with HAL libraries that call into those until we have built an entire python library framework,
lets call it NeuroCython, and we now have a full chain of software logic.

How about platforms? Well, we would need to standardize the digital interface. This means we would be shutting out purely analog solutions, but fully
digital and mixed-signal would use the agreed upon assembly/C for the CPU/controller that is embedded into the chip that talks to the custom hardware.
Thus platform suppliers would only need to make sure that the digital controller interface was the same across the board, but the custom computing chips
could be the same, so long as data is presented from and to the controller was similar. This is probably a naive approach in the world of cold hard
capitalism, but is the solution I would propose to meet this gap in a CMOS world where digital computation reigns supreme.

(4) What unique metrics would you propose for evaluating neuromorphic systems that go beyond traditional performance measures like accuracy or throughput? How would you standardize these across diverse neuromorphic architectures?

I don't think we can have an answer for this question with the current trends. No one seems to agree on what Neuromorphic computing is, what should
matter, and how it should operate. Throughput still seems like the best measurement tool to me, but one thing to consider would be how long it takes
synthesizable data from sensors (as I've said I think robotics is the key here) to the actual computation array. Another possibility is computation
per neuron (CPN) that could calculate the work done per-neuron in a chip. It might be unwise for neurons to do too much or too little computation. We
may also want to consider signal density in the system, how much entropy it can handle, and how it deals with sparsity. All ideas, but none are practical
measurements that we can do today. To standardize ANYTHING across the Neuromorphic Compute landscape would require custom hardware with custom software 
(see the points in question 3). This would require real intuition in what kind of problems are these circuits are trying to solve, and how to generalize
them to electrical stimuli. What I mean by this is that whether you are processing audio, images, or test it all is eventually prescribed to simple or
some form of electrical pulses. Is there a generalizable pattern that is true in all Neuromorphic Computing that we can take advantage of and create a
generalizable test bench of pulses to mimic this? How could we measure these? That, personally, does not seem answerable with the current way we are
building these chips today.

(5) How might the convergence of emerging memory technologies (like memristors or phase-change memory) with neuromorphic principles lead to new computational capabilities not possible with traditional von Neumann architectures? What specific research directions seem most promising?

I believe the convergence of memory technologies and neuromorphic principles could lead to a large elimination of memory redundancy of current
von Neumann computing. We would be able to have in memory capability and instead send spikes or simple bus transactions to memory to allow for
computation that does not require large memory management and movement. In fact, in these systems I believe memory movement would be held exclusively
for non-linear (in current technology) calculations. Meaning more and more can be done at the cache level with very little interference with memory
removing some of the complexity of memory controllers (or outright elimination of them) and memory hierarchies. This may also allow us to move forward
with better algorithms and focus less on the hassle of optimizing for memory and space complexity in the algorithms we choose and design.

I said it above but I'll reiterate here that I see this as a material science and device physics problem. I think sparsity and other computation is
promising, but I struggle to see a world where revision of our understanding of computing doesn't come into play. This also means a close examination
on what hardware is, what software is, and what we really mean by computing. Can we create new material and devices? Can we manufacture them? Can we
program those devices? What can we do with those based on traditional algorithms? How would the I/O work? I think this is where we will see
Neuromorphic Computing come into its own. It is still important we do SW/HW co-design and think about the future, but how we move forward with computing
and how that looks, to me, will determine what the future of Neuromorphic Computing is.



