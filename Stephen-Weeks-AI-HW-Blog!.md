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



