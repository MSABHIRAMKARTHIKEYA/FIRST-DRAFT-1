import random
word_list = ["apple", "banana", "grape", "mango", "orange"]
word = random.choice(word_list)
guessed_letters = []
display = ["_"] * len(word)
attempts = 6
stages = [
    """
       ------
       |    |
       |
       |
       |
       |
    """,
    """
       ------
       |    |
       |    O
       |
       |
       |
    """,
    """
       ------
       |    |
       |    O
       |    |
       |
       |
    """,
    """
       ------
       |    |
       |    O
       |   /|
       |
       |
    """,
    """
       ------
       |    |
       |    O
       |   /|\\
       |
       |
    """,
    """
       ------
       |    |
       |    O
       |   /|\\
       |   /
       |
    """,
    """
       ------
       |    |
       |    O
       |   /|\\
       |   / \\
       |
    """
]
print("🎯 Welcome to Hangman!")
print("Guess the word letter by letter.\n")
while attempts > 0 and "_" in display:
    print(stages[6 - attempts])
    print("Word:", " ".join(display))
    print("Guessed letters:", guessed_letters)
    print("Attempts left:", attempts)
    guess = input("Enter a letter: ").lower()
    if len(guess) != 1 or not guess.isalpha():
        print("⚠️ Please enter a single valid letter.\n")
        continue
    if guess in guessed_letters:
        print("⚠️ You already guessed that letter.\n")
        continue
    guessed_letters.append(guess)
    if guess in word:
        print("✅ Correct guess!\n")
        for i in range(len(word)):
            if word[i] == guess:
                display[i] = guess
    else:
        attempts -= 1
        print("❌ Wrong guess!\n")
if "_" not in display:
    print("🎉 You won! The word was:", word)
else:
    print(stages[6])
    print("💀 You lost! The word was:", word)
