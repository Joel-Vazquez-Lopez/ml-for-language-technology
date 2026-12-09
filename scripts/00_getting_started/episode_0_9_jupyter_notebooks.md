# Episode 0.9 · Jupyter notebooks

Narration script, one section per scene. The *On screen* lines describe the animation. The draft videos use a temporary synthetic voice; these words are what gets recorded.

## 1. Intro

In the last videos, you cloned the course repository. Now let's open it.

Inside the notebooks folder, the files end in .ipynb. These are Jupyter notebooks, and they are where you will try every idea in this series yourself.

In this video: what a notebook is, two ways to open one, how to run it, and the one mistake almost every beginner makes.

*On screen:* Folder path opens down to notebook_1_classification.ipynb, highlighted. An agenda of four items, the last in red pen.

## 2. What is a notebook?

A notebook is a document that you can run.

It is made of cells. Some cells are text: explanations, headings, lists. Other cells are code.

When you run a code cell, its result appears right below it: a number, a table, or a plot.

Think of a lab notebook. The explanation, the experiment and the result sit together on one page. That is why notebooks are so popular in machine learning: you can see every step, and what it produced.

*On screen:* A notebook page builds: a text cell, a code cell, its output table. Side labels: text cell, code cell, output.

## 3. Two ways to open it

There are two ways to open a notebook.

The quickest is Google Colab. It runs in your browser, so there is nothing to install. You open the notebook straight from GitHub, and save your own copy to Google Drive.

The other way is your own computer. You install Python and Jupyter, go to the repository folder in your terminal, and type jupyter lab. Editors like VS Code can open notebooks too.

Colab is the easiest place to start. Your own computer works offline, and fits better with git. Both run exactly the same notebooks.

*On screen:* Two columns: a browser window (Colab) and a laptop with a terminal (jupyter lab). Tags compare them.

## 4. Running cells

Let's open notebook one, on classification. Click a code cell, and press Shift and Enter. The cell runs, and the cursor jumps to the next one.

While a cell is running, you see a star next to it. When it finishes, the star becomes a number: one for the first cell you ran, two for the second, and so on.

Those numbers matter. They tell you the order in which things actually happened.

Text cells run too. Press Shift and Enter on one, and it turns into formatted text.

*On screen:* Key caps Shift + Enter; cell prompts go from [ ] to [*] to [1], [2], [3]; outputs appear.

## 5. The kernel

Behind every notebook there is a running Python program, called the kernel. This is where your code really runs.

When a cell creates a variable, the kernel remembers it. So a later cell can use a table that an earlier cell loaded.

The important part: the kernel remembers what you ran, not what you see on the page. And that leads to the classic mistake.

*On screen:* The notebook on the left, the kernel's memory on the right; variables drop into memory as cells run.

## 6. The classic mistake

Here is a cell that scales the numbers in our data: X = X / 100. You run it once, and everything looks fine.

Then you run it again, maybe by accident. Now the numbers are divided by one hundred twice. The page looks almost the same, but the data in the kernel has changed.

The same happens when you delete a cell. Its variable stays in the kernel, so the notebook keeps working for you, until someone runs it from the top, and it breaks.

The fix is simple. Before you trust a result, or share a notebook, restart the kernel and run all the cells from top to bottom. Both Jupyter and Colab have this in their menus.

If it works from the top in one go, it really works.

*On screen:* X = X / 100 runs twice; the values in memory shrink twice, in red. A deleted cell leaves its variable behind. Restart and run all rebuilds memory in order.

## 7. When something goes wrong

Three problems show up all the time. Here is what they usually mean.

Module not found means a library is missing. Install it with pip install, followed by its name. Inside a notebook cell, put an exclamation mark in front.

Name is not defined usually means you skipped a cell above. Run the cells in order.

And if there is no error, but the results look strange, think of the kernel. Restart, and run all.

*On screen:* Three error cards, each with its fix: !pip install ucimlrepo; run the cells above; Restart & run all.

## 8. Notebooks and git

Two tips for notebooks and git.

First: before you experiment, make your own copy of a course notebook. Then, when new course material arrives with git pull, your changes and the course changes cannot collide in a merge conflict.

Second: a notebook file also stores its outputs, the tables and the plots. That makes files big and hard to compare. In your own projects, clear the outputs before you commit, and keep big datasets out of git, like we saw in the last video.

*On screen:* A course notebook and my_notebook_1.ipynb side by side; git pull updates only the course file. Then the .ipynb opened up: cells plus heavy outputs; clear outputs.

## 9. Recap

So: a notebook is a document you can run, made of text cells and code cells.

You can open it in Colab or on your own computer. Shift and Enter runs a cell. The numbers show the order things happened. And the kernel remembers what you ran, not what you see.

When in doubt: restart, and run all.

Now everything is ready. In the next video, we finally ask the main question of this series: what is machine learning?

*On screen:* A checklist; end card: Next, What is machine learning?
