# Rock-Paper-Scissor-Game-
import random

def get_computer_choice():
    return random.choice(["rock", "paper", "scissors"])

def determine_winner(player, computer):
    if player == computer:
        return "tie"
    wins = {"rock": "scissors", "paper": "rock", "scissors": "paper"}
    return "player" if wins[player] == computer else "computer"

def play():
    print("\n🎮 Rock Paper Scissors!")
    print("=" * 30)
    player_score = 0
    computer_score = 0
    round_num = 0

    while True:
        print(f"\nScore → You: {player_score} | Computer: {computer_score}")
        print("Enter: rock, paper, scissors, or quit")
        player = input("Your choice: ").strip().lower()

        if player == "quit":
            print(f"\nGame over! Final Score → You: {player_score} | Computer: {computer_score}")
            if player_score > computer_score:
                print("🏆 You win overall!")
            elif computer_score > player_score:
                print("💻 Computer wins overall!")
            else:
                print("🤝 It's a tie overall!")
            break

        if player not in ("rock", "paper", "scissors"):
            print("❌ Invalid choice. Please enter rock, paper, or scissors.")
            continue

        round_num += 1
        computer = get_computer_choice()
        print(f"\nRound {round_num}: You chose {player} | Computer chose {computer}")

        result = determine_winner(player, computer)
        if result == "player":
            player_score += 1
            print("✅ You win this round!")
        elif result == "computer":
            computer_score += 1
            print("❌ Computer wins this round!")
        else:
            print("🤝 It's a tie!")

if __name__ == "__main__":
    play()
