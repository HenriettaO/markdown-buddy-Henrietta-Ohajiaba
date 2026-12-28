**AI Assistance Declaration:** I used Microsoft Copilot for README documentation, Markdown formatting suggestions, and writing assistance. Prompts used: See AI_Appendix.md for the prompts and recorded AI responses. I verified outputs by running my R script in Posit Cloud, checking the Markdown preview in GitHub, and comparing my README structure with the tidyverse/dplyr repository. All final calculations were checked by me. I am responsible for the accuracy and originality of this work.

# AI Assistance Appendix

**Student:** Henrietta Ohajiaba  
**Course:** BDA400 - Data Science Tools and Techniques  
**Assignment:** Assignment 1 - Markdown Buddy  
**AI Tool:** Microsoft 365 Copilot  
**AI Model:** GPT-6 reasoning model  
**Date:** December 27, 2026  

## 1. Purpose of AI Assistance

I used Microsoft Copilot to help organize and improve the documentation for my R project.

The AI helped me understand Markdown formatting, organize README sections, and document my R script.

My project uses student_scores.R to calculate the average of four synthetic student scores.

## 2. AI Prompts and Responses
The following section records the provided prompts and summarizes the AI guidance used while developing my documentation.

### Prompt 1: README Structure

**Prompt:**

Explain what sections a good GitHub README for an R data analysis project should include.

**Key AI Response:**

A good README for an R data analysis project should include:

1. Project Overview: Explains the project's purpose.
2. Installation: Lists the required software and packages.
3. Dataset: Describes the data being analyzed.
4. Project Files: Identifies the important project files.
5. Example Usage: Explains how to run the R script.
6. Expected Output: Describes the results.
7. License: Provides licensing information.
8. AI Assistance Disclosure: Explains how AI supported the project.

These sections help readers understand and use the project.

### Prompt 2: README Refinement

**Prompt:**

Revise the sections list so it’s concise and uses Markdown headers and bullet formatting.

**Key AI Response:**

The AI suggested organizing the README using the following Markdown structure:

- Project Overview
  - Project purpose
  - Main objectives

- Installation
  - Required software
  - Required packages

- Dataset
  - Data source
  - Variables used

- Project Files
  - R scripts
  - Documentation files

- Example Usage
  - Code examples
  - Instructions for running the script

- Expected Output
  - Results produced by the script

- License
  - Licensing information

- AI Assistance Disclosure
  - AI tools used
  - Verification performed

### Prompt 3: Markdown Validation

**Prompt:**

Check the Markdown syntax for correctness and readability.

**Key AI Response:**

The proposed Markdown outline uses valid heading syntax and bullet formatting.

The structure is readable because:

- Headings are organized into sections.
- Bullet points separate important information.
- Section titles clearly describe their contents.

The AI recommended keeping heading levels consistent and leaving blank lines between sections.

### Prompt 4: README Generation

**Prompt:**

Here’s a summary of my R project: My project uses a script called student_scores.R to calculate the average of four synthetic student scores (70, 80, 90, and 100). The script uses base R and produces an average of 85. Generate a professional README.md file using Markdown.

**Key AI Response:**

The AI suggested the following README content:

**Project Title:** Student Scores Analysis

**Project Overview:** The project demonstrates basic data analysis in R by calculating the average of four synthetic student scores.

**Installation:** The project requires R and an environment such as RStudio or Posit Cloud. No additional R packages are required.

**Dataset:** Four synthetic student scores: 70, 80, 90, and 100.

**Example Code:** The R script creates a numeric vector, calculates the mean, and displays the result.

**Expected Output:** 85.

**License:** The project was created for educational purposes, and no software license has been selected.

I used these suggestions to organize the README documentation for my project.

### Prompt 5: README Improvement

**Prompt:**

Add sections for Installation, Example Code, and License. Keep tone concise and professional.

**Key AI Response:**

The AI recommended including the following information:

**Installation**

- Use RStudio or Posit Cloud.
- Open student_scores.R.
- Run the script.

**Example Code**

- Create four synthetic student scores.
- Calculate the average using mean().
- Display the result using print().

**License**

- The project was created for educational purposes.
- No software license has been selected.

These sections help explain how the project works and how readers can use it.

### Prompt 6: Final README Review

**Prompt:**

Review the Markdown for syntax errors and suggest 2 improvements for clarity.

**Key AI Response:**

The README uses appropriate Markdown headings, bullet points, numbered lists, and code blocks.

The AI suggested two improvements:

1. Clarify the Project Files section by identifying which files are available and which are still being prepared.

2. Improve the AI Assistance Disclosure by including the actual prompts used, verification methods, and changes made after reviewing AI suggestions.

These improvements help make the README clearer and more transparent.

## 3. Verification

I reviewed the AI-generated documentation and tested my R script using Posit Cloud.

I verified the calculation manually by adding the four student scores (70 + 80 + 90 + 100 = 340) and dividing the total by 4 to get an average of 85. This matched the result produced by the R script in Posit Cloud.

The script used four synthetic student scores:

- 70
- 80
- 90
- 100

I ran the script and confirmed that the output was:

    [1] 85

I also previewed the README in GitHub to check that the Markdown headings and lists displayed correctly.

I created an R Markdown document and used the Knit feature to check its formatting and output.

## 4. Changes Made After AI Assistance

After reviewing the AI suggestions, I made the following changes:

1. Updated the README to describe my actual R project.
2. Added information about student_scores.R.
3. Included the software requirements and example R code.
4. Added the expected output.
5. Created student_scores.Rmd to document the script.
6. Added an AI Assistance Disclosure section.

## 5. AI Assistance Declaration

I used Microsoft Copilot for documentation structure, formatting suggestions, and writing assistance.

The AI helped me organize the README and R Markdown documentation.

I verified the R script by running it in Posit Cloud and reviewing the output.

I am responsible for the accuracy and originality of my submitted work.

## 6. Additional Verification

The README structure was compared with the tidyverse/dplyr GitHub repository. The comparison and findings are documented in Section 7 below.

## 7. README Comparison With a Real GitHub Repository

### Repository Reviewed

Repository: tidyverse/dplyr

URL: https://github.com/tidyverse/dplyr

### Comparison

I compared my README with the README from the tidyverse/dplyr
GitHub repository.

The dplyr README includes a project overview, installation
instructions, usage examples, and code blocks.

My README also includes a project overview, installation
instructions, example R code, and expected output.

Both READMEs use Markdown headings and organized sections
to explain their projects.

One difference is that dplyr provides more detailed usage
examples because it is a larger software project.

My README focuses on a simple R script that calculates
the average of four synthetic student scores.

### What I Learned

This comparison helped me understand that a good README
should clearly explain what a project does and how to use it.

I also learned that including code examples and installation
instructions makes documentation easier to understand.

### Verification Result

My README follows several documentation practices used
in the tidyverse/dplyr repository.

The structure is appropriate for my small R project.

## 8. R Markdown Documentation: AI Prompts and Responses

### Prompt 7: R Markdown Structure

**Prompt:**

Here's my R script description: The script student_scores.R uses four synthetic student scores (70, 80, 90, and 100). It calculates their average using the mean() function and displays the result using print(). Suggest Markdown formatting and code block examples.

**Key AI Response:**

The AI suggested organizing the R Markdown document into sections explaining the script's purpose, inputs, code, outputs, and dependencies.

It also recommended using an R code chunk to display the script clearly.

### Prompt 8: R Markdown Refinement

**Prompt:**

Add syntax highlighting and improve section organization (e.g., # Purpose, ## Inputs, ## Outputs).

**Key AI Response:**

The AI recommended using Markdown headings to organize the document.

Suggested sections included:

- Purpose
- Inputs
- R Code
- Outputs
- Dependencies
- Verification
- AI Assistance

The AI also suggested using an R Markdown code chunk for syntax highlighting.

### Prompt 9: R Markdown Validation

**Prompt:**

Is the Markdown consistent with RMarkdown best practices?

**Key AI Response:**

The R Markdown document follows several common formatting practices.

It includes:

- A YAML header with the document title, author, date, and output format.
- Clear headings and sections.
- An R code chunk containing the script.
- A description of the expected output.
- Documentation of dependencies and verification.

The document should be knitted to HTML to confirm that the headings, code, and output render correctly.

### Changes Made After AI Assistance

I organized my R Markdown document using the suggested headings.

I added the R script, described its inputs and outputs, and included information about the required software.

I tested the script in Posit Cloud and confirmed that the average was 85.

I also reviewed the document using the Knit feature.
