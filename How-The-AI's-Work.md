Welcome to the Chess wiki!


More information about how the Ai's work will go here

General Information: 

In order for the program to recognize where to move in the game, the board is first translated into a points array. Each difficulty will have its own tailored weights in the attempt to make them more difficult. I am assuming this is the correct way to do this because i saw a video many many years ago on making chess bots and this seemed to be what they were doing

So what does that mean? Well if you have our chessboard array here like this:

```
const startingPositions: Array<string[]>  = [
    ["rook", "knight", "bishop", "king", "queen", "bishop", "knight", "rook"],
    ["pawn", "pawn", "pawn", "pawn", "pawn", "pawn", "pawn", "pawn"],
    ["", "", "", "", "", "", "", ""],
    ["", "", "", "", "", "", "", ""],
    ["", "", "", "", "", "", "", ""],
    ["", "", "", "", "", "", "", ""],
    ["wpawn", "wpawn", "wpawn", "wpawn", "wpawn", "wpawn", "wpawn", "wpawn"],
    ["wrook","wknight","wbishop","wqueen","wking","wbishop","wknight","wrook",],
  ]
```
The Easy AI will first translate the board before every move into its number counterpart. So the above array would look like this ( as it is built currently as i am writing this ) 

```
let defaultPointsBoard: number[][] = [
        [1,1,1,1,1,1,1,1],
        [1,1,1,1,1,1,1,1],
        [1,2,2,2,2,2,2,3],
        [3,4,4,4,4,4,4,3],
        [3,4,4,4,4,4,4,3],
        [1,2,2,2,2,2,2,1],
        [1,1,1,1,1,1,1,1],
        [1,1,1,1,1,1,1,1],
    ]
```

After adding peices:
```

[-999, -999, -999, -999, -999, -999, -999, -999]
[-999, -999, -999, -999, -999, -999, -999, -999]
[1, 2, 2, 2, 2, 2, 2, 3]
[3, 4, 4, 4, 4, 4, 4, 3]
[3, 4, 7, 4, 4, 4, 4, 3]
[1, 2, 2, 2, 2, 2, 2, 1]
[4, 4, 1, 4, 4, 4, 4, 4]
[8, 7, 8, 13, -99, 8, 7, 8]
```

as it stands the program translates friendly pieces to an ungodly small number, same thing for the other team's king (this will probably change)

From there the different models will do different things as described below.


Easy: The first iteration

Calling these AI's is sort of an exaggeration, its more of a very complicated calculator, but hey if this is considered the first AI i have built I will not try and contest that!

After getting the move board as described above, the Easy Ai will just attempt to find its way to the highest number on the board. If it cant make it there, then it will attempt to move to the second highest point on the board. So on and so forth. So with that being said, right off the bat the AI is quite literally going to try and capture your queen instantly. It has no strategy other than moving to high value places on the board.

That is literally it

