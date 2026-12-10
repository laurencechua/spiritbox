# Spirit Box: At Dead of Night

A haunted school puzzle game that works like a **Capture the Flag (CTF) challenge, but for Data Structures and Algorithms**.

The school is dark and the doors are locked. Your friend is trapped upstairs, and the professor is looking for you. Each room holds a puzzle. Solve it to get a flag, enter the flag, and the next door opens.

## How to play

1. Open `index.html` in a web browser. There is nothing to install.
2. Read the story for the room and solve its puzzle.
3. Copy the flag that appears, which looks like `nextroom{...}`.
4. Paste it into the flag box and click **Open door**.
5. Repeat until you have cleared all ten rooms and reached the ending.

If you get stuck, some rooms let you **Ask the ghost** for a hint. Every room also has a **Why it works** section that explains the idea in plain English.

## The rooms

| Floor | Room | Challenge | What it teaches |
|---|---|---|---|
| 2 | M201 | The whisper | Arrays and string search |
| 2 | M202 | The broken chain | Linked lists |
| 2 | M210 | Bracket spells | Stacks |
| 2 | M215 | Pass the lantern | Queues |
| 3 | M303 | The loudest ghost | Linear Search |
| 3 | M309 | Higher or lower | Binary Search |
| 3 | M312 | Swap the neighbours | Bubble Sort |
| 4 | M401 | Merge two lines | The merge step of Merge Sort |
| 4 | M416 | Predict, then prove it | Selection Sort and Merge Sort speed (Big O) |
| 4 | M405 | The backward code | Reversing with a stack |

## Good to know

- **Progress is saved** in your browser, so refreshing keeps your open doors and your current room.
- **Reset door** restarts the room you are viewing. If you had already finished it, the doors after it lock again.
- **Reset all progress** starts the whole game over.
- **Flags change** every time the page loads, so an old flag will not work after a refresh.
- **The speed test in M416** can freeze the page for 10 seconds or more. This is expected.
- **Ghost records:** the game uses 1,000 made-up records. It reads `ghosts.csv` if one is next to the page, and otherwise creates the records itself.

## Built with

A single `index.html` file using plain HTML, CSS and JavaScript.
