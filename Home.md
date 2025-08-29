# Labyrinth

The Labyrinth game has been developed as an example [OCR A-Level Computer Science](https://www.ocr.org.uk/qualifications/as-and-a-level/computer-science-h046-h446-from-2015/) project. Games are a popular choice for projects; however, the emphasis must be on algorithms, rather than graphics (but a graphical user interface is expected). I estimate that the project with report is less than 200 hours of work.

My [Connect4]( https://github.com/MartinButlerAAA/Connect4) game is another example A-Level project, which includes an example project report. The project is worth 20% of the overall course mark; all project marks are awarded for the report. The examiner will not look at or run the software. However, it is recommended that the report includes a link to a YouTube Video software demonstration.

The algorithms to create the maze for each level and move around the maze (in 2D) were developed as a Visual Studio console program. The C code was then ported to the Wii U, where graphics functions (mainly to draw lines and text) were re-used from Connect4.

The project is only viable if the mazes are created by the software, rather than using fixed mazes developed by the author. I investigated different approaches to generate random mazes.

Approach 1: Start with a solid array (as shown on the left), then cut corridors through this starting from one corner. Make sure each new corridor intersects at least one existing corridor. 

![Approach1](https://github.com/user-attachments/assets/e4a22d6d-b141-4598-95ff-a9dcaf27bd86)

Approach 2: Start with an array filled with concentric squares of blocks to form walls and concentric corridors. Add one block to each concentric corridor and at least one gap to each concentric wall. This will always have a way through, but will mean each maze is similar. 

![Approach2](https://github.com/user-attachments/assets/fb67e440-57b4-46da-9b16-9fbee79f38ab)

Approach 3: Start with an empty array and start drawing a spiral wall of blocks from the middle, then periodically reverse the direction of the spiral. As the wall is continuous, there will always be a way through the maze. 

![Approach3](https://github.com/user-attachments/assets/e5057c12-5633-494f-8851-041e323a4c5c)

The third approach has the drawback that there are long straight corridors with few turnings. I also gave up on developing an algorithm, as it turned out to be far more difficult than I expected to persuade a computer to use the above approach.

Approach 4: After purchasing the board game [Labyrinth](https://www.ravensburger.co.uk/en-GB/products/games/family-games/labyrinth-26448), I realised this was the best way to generate mazes. The maze is created by connecting a lot of blocks with multiple exits (see below).

![Approach4a](https://github.com/user-attachments/assets/1848dbf2-58ee-4b4a-997f-fcf8aef6753e)

Using combinations of the above 3x3 blocks, a complete maze can be assembled. The more blocks used, the more complex the maze becomes, as shown below:

![Approach4b](https://github.com/user-attachments/assets/f4f28a9a-b9ae-4bde-b21b-af11b78db97a)

I realised that the approach could be simplified further, if only the 3-way junctions were used. This would give a maze with many side turnings.

Most of the marks for the A-Level project would therefore be obtained by writing about the development of the maze generation algorithm, showing prototype code and describing the difficulties encountered. In fact, it is better to have some problems, as there are more marks for describing how these are overcome.

## 3D Display

To display in 3D, an array for the view along a corridor needs to be extracted for the current position in the maze. The player will see a three-dimensional view of the maze from their current position. 

![Pic5](https://github.com/user-attachments/assets/f6afe219-aead-4c1f-b8e9-1b26adedda37)

The below example displays match the above array examples:

The Corridor is rendered into 3D as follows:

![Pic6](https://github.com/user-attachments/assets/d519e066-cf1c-4a4b-aac0-faad647975f4)

The Blocked corridor example is rendered as follows:

![Pic7](https://github.com/user-attachments/assets/3294fcaf-564f-477e-ba52-549e4fb4bd70)

And a corridor with side passages is rendered as follows:

![Pic8](https://github.com/user-attachments/assets/5699fd8f-230f-4a37-9236-b0686d8bc788)

Rotation is shown by sliding the image onto the screen from the opposite side than the direction of turn. This is enough to give the impression of turning.

The project report needs to describe the overall requirements for the project, how the project was developed and post development testing. All marks are allocated based on the contents of the project report.
