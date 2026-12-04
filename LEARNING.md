# Reflection: GuessQuest Assignment

## 1. What does CMake do, and how is it different from a compiler?
CMake is a build-system generator rather than a compiler. When running cmake -S . -B build, CMake reads CMakeLists.txt, verifies source paths and include directories, and generates native build files (such as Makefiles). By contrast, a compiler like g++ (invoked during cmake --build build) translates C++ source files (.cpp) into object files and links them into the final ./build/guessquest executable. For example, a missing source path in CMakeLists.txt fails during CMake's configuration phase, whereas missing header paths or unlinked .cpp targets fail later during compilation or linking.

## 2. How do git add, git commit and git push differ?
git add stages selected changes (such as CMakeLists.txt or src/game.cpp) from the working directory into the staging area so they are prepared for a snapshot. git commit saves that staged snapshot permanently into the local repository history with a descriptive message on the active branch. git push uploads local branch commits to a remote repository on GitHub (origin), making them available for pull requests and code review.

## 3. Why did the conflict happen, and how did you resolve it?
The conflict in src/game.cpp happened because feature/limited-attempts (already merged into main) and feature/hints both modified the exact same else block inside the guess loop. After merging main into feature/hints, I inspected the <<<<<<<, =======, and >>>>>>> markers and combined both behaviors: decrementing attemptsRemaining first so a fifth wrong guess immediately ends the game, while still printing "Too low!" or "Too high!" on earlier wrong guesses.

## 4. Which error took longest to understand, and what did you learn?
The linking/build errors in CMakeLists.txt and understanding the difference between origin (my fork) and upstream (the starter repository) took longest to grasp. I learned how CMake connects headers and multiple .cpp files into a single target and how feature branches keep fixes isolated until merged cleanly via pull requests.
