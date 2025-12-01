# game
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tic-Tac-Toe Pro</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap" rel="stylesheet">
    <style>
        /* Custom styles for the game board */
        :root {
            --primary-color: #f87171; /* Red-400 */
            --secondary-color: #3b82f6; /* Blue-500 */
            --bg-color: #1f2937; /* Gray-800 */
            --cell-bg: #374151; /* Gray-700 */
            --border-color: #4b5563; /* Gray-600 for the grid lines */
            --text-color: #f9fafb; /* White */
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        /* The 3x3 grid container */
        .board {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            grid-template-rows: repeat(3, 1fr);
            width: 90vw; /* Fluid width */
            max-width: 400px; /* Max size for desktop */
            height: 90vw;
            max-height: 400px;
            /* REMOVED GAP: using borders instead for the classic grid look */
            background-color: var(--cell-bg);
            border-radius: 1rem;
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.5);
            /* Add outer border for definition */
            border: 4px solid var(--border-color);
            overflow: hidden; /* Keeps internal borders clean */
        }

        /* Individual cells */
        .cell {
            background-color: var(--cell-bg);
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 4rem;
            cursor: pointer;
            /* Removed individual border-radius to match grid aesthetic */
            transition: background-color 0.15s ease, transform 0.1s ease;
            user-select: none;
            /* ADDED BORDERS for the grid lines */
            border-right: 4px solid var(--border-color);
            border-bottom: 4px solid var(--border-color);
        }
        
        /* Remove right border on the last column cells (indices 2, 5, 8) */
        .board > div:nth-child(3n) {
            border-right: none;
        }

        /* Remove bottom border on the last row cells (indices 6, 7, 8) */
        .board > div:nth-child(n+7) {
            border-bottom: none;
        }


        .cell:hover:not(.occupied) {
            background-color: #4b5563; /* Gray-600 */
        }

        /* Styling for 'X' and 'O' content */
        .cell-x {
            color: var(--primary-color);
            text-shadow: 0 0 10px rgba(248, 113, 113, 0.7);
        }

        .cell-o {
            color: var(--secondary-color);
            text-shadow: 0 0 10px rgba(59, 130, 246, 0.7);
        }

        /* Win highlight */
        .win {
            background-color: rgba(74, 222, 128, 0.8); /* Green-400 with transparency */
            color: white;
            animation: pulse 1s infinite alternate;
        }

        @keyframes pulse {
            from {
                opacity: 0.9;
                transform: scale(1.0);
            }
            to {
                opacity: 1.0;
                transform: scale(1.02);
            }
        }

        /* Status message box */
        #status-box {
            min-height: 3rem;
        }

        /* Responsive font size adjustment for symbols */
        @media (min-width: 400px) {
            .cell {
                font-size: 6rem;
            }
        }
    </style>
</head>
<body class="p-4 sm:p-8">

    <div class="flex flex-col items-center justify-center w-full max-w-lg mx-auto">
        <h1 class="text-4xl sm:text-5xl font-extrabold mb-8 text-white">
            <span class="text-red-400">Tic</span>-<span class="text-blue-500">Tac</span>-Toe
        </h1>

        <!-- Status & Reset Area -->
        <div class="w-full bg-gray-700 p-4 mb-6 rounded-xl shadow-lg flex flex-col sm:flex-row justify-between items-center space-y-4 sm:space-y-0 sm:space-x-4">
            <div id="status-box" class="text-xl font-semibold text-center sm:text-left text-gray-200 flex-grow">
                Player X's Turn
            </div>
            <button id="reset-button" class="px-6 py-2 bg-pink-600 hover:bg-pink-700 text-white font-bold rounded-lg shadow-md transition transform hover:scale-105 duration-200">
                New Game
            </button>
        </div>

        <!-- Game Board -->
        <div id="board" class="board mb-8">
            <div class="cell" data-index="0"></div>
            <div class="cell" data-index="1"></div>
            <div class="cell" data-index="2"></div>
            <div class="cell" data-index="3"></div>
            <div class="cell" data-index="4"></div>
            <div class="cell" data-index="5"></div>
            <div class="cell" data-index="6"></div>
            <div class="cell" data-index="7"></div>
            <div class="cell" data-index="8"></div>
        </div>
        
        <!-- Link to Cloud Game (New Addition) -->
        <a href="[PASTE_YOUR_CLOUD_GAME_URL_HERE]" target="_blank" class="w-full text-center px-6 py-3 bg-green-500 hover:bg-green-600 text-white font-bold rounded-lg shadow-md transition transform hover:scale-105 duration-200 mb-8">
            Play the Multiplayer Score Tracker (Cloud Game)
        </a>
        
    </div>

    <script>
        // Game State Variables
        let board = ["", "", "", "", "", "", "", "", ""];
        let currentPlayer = "X";
        let isGameActive = true;

        // DOM Elements
        const cells = document.querySelectorAll('.cell');
        const statusBox = document.getElementById('status-box');
        const resetButton = document.getElementById('reset-button');
        const boardElement = document.getElementById('board');

        // Winning Combinations (indices of the board array)
        const winningConditions = [
            [0, 1, 2], [3, 4, 5], [6, 7, 8], // Rows
            [0, 3, 6], [1, 4, 7], [2, 5, 8], // Columns
            [0, 4, 8], [2, 4, 6]             // Diagonals
        ];

        // --- Core Game Functions ---

        /**
         * Updates the status message displayed to the user.
         * @param {string} message The message to display.
         * @param {string} color Tailwind CSS color class (e.g., 'text-red-400')
         */
        const updateStatus = (message, color = 'text-gray-200') => {
            statusBox.innerHTML = `<span class="${color}">${message}</span>`;
        };

        /**
         * Checks if the current board state results in a win or a draw.
         */
        const checkResult = () => {
            let roundWon = false;
            let winningCells = [];

            // 1. Check for a Win
            for (let i = 0; i < winningConditions.length; i++) {
                const condition = winningConditions[i];
                const a = board[condition[0]];
                const b = board[condition[1]];
                const c = board[condition[2]];

                if (a === "" || b === "" || c === "") {
                    continue; // Skip if any cell is empty
                }

                if (a === b && b === c) {
                    roundWon = true;
                    winningCells = condition;
                    break;
                }
            }

            if (roundWon) {
                isGameActive = false;
                updateStatus(`Player ${currentPlayer} Wins!`, currentPlayer === "X" ? 'text-red-400' : 'text-blue-500');
                
                // Highlight the winning cells
                winningCells.forEach(index => {
                    cells[index].classList.add('win');
                });
                return;
            }

            // 2. Check for a Draw (No empty cells left)
            if (!board.includes("")) {
                isGameActive = false;
                updateStatus(`It's a Draw!`, 'text-yellow-400');
                return;
            }

            // 3. Continue Game
            handlePlayerChange();
        };

        /**
         * Switches the current player and updates the status.
         */
        const handlePlayerChange = () => {
            currentPlayer = currentPlayer === "X" ? "O" : "X";
            const colorClass = currentPlayer === "X" ? 'text-red-400' : 'text-blue-500';
            updateStatus(`Player ${currentPlayer}'s Turn`, colorClass);
        };

        /**
         * Handles a click event on a game cell.
         * @param {Event} clickedCellEvent The event object from the click.
         */
        const handleCellClick = (clickedCellEvent) => {
            const clickedCell = clickedCellEvent.target;
            const clickedCellIndex = parseInt(clickedCell.getAttribute('data-index'));

            // Check if the cell is already played or if the game is over
            if (board[clickedCellIndex] !== "" || !isGameActive) {
                return;
            }

            // 1. Update the game state (board array)
            board[clickedCellIndex] = currentPlayer;
            
            // 2. Update the UI
            clickedCell.innerHTML = currentPlayer;
            clickedCell.classList.add('occupied', currentPlayer === "X" ? 'cell-x' : 'cell-o');

            // 3. Check the result
            checkResult();
        };

        /**
         * Resets the game state and the board UI.
         */
        const handleResetGame = () => {
            board = ["", "", "", "", "", "", "", "", ""];
            currentPlayer = "X";
            isGameActive = true;
            
            // Reset UI for all cells
            cells.forEach(cell => {
                cell.innerHTML = "";
                cell.classList.remove('occupied', 'cell-x', 'cell-o', 'win');
            });

            updateStatus(`Player X's Turn`, 'text-red-400');
        };

        // --- Initialization ---

        // Add event listeners to all cells
        cells.forEach(cell => {
            cell.addEventListener('click', handleCellClick);
        });

        // Add event listener to the reset button
        resetButton.addEventListener('click', handleResetGame);

        // Initial status display
        updateStatus(`Player X's Turn`, 'text-red-400');

    </script>
</body>
</html>
