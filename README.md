# Codsoft-internship-task-4
import random

def get_computer_choice():
    """Randomly selects the computer's choice."""
    return random.choice(['rock', 'paper', 'scissors'])

def get_user_choice():
    """Prompts the user for their choice and validates the input."""
    while True:
        user_input = input("Choose rock, paper, or scissors: ").lower().strip()
        if user_input in ['rock', 'paper', 'scissors']:
            return user_input
        else:
            print("Invalid choice. Please enter 'rock', 'paper', or 'scissors'.")

def determine_winner(user_choice, computer_choice):
    """Determines the winner based on the game rules."""
    if user_choice == computer_choice:
        return "tie"
    
    # Rock beats scissors, Scissors beats paper, Paper beats rock
    if (user_choice == 'rock' and computer_choice == 'scissors') or \
       (user_choice == 'scissors' and computer_choice == 'paper') or \
       (user_choice == 'paper' and computer_choice == 'rock'):
        return "user"
    else:
        return "computer"

def play_game():
    """Main function to run the Rock, Paper, Scissors game."""
    
    print("👋 Welcome to Rock, Paper, Scissors! 👋")
    print("Let's see if you can beat the computer.")
    print("-" * 30)
    
    user_score = 0
    computer_score = 0
    
    # Loop for playing multiple rounds
    while True:
        print(f"\nCurrent Score: You - {user_score} | Computer - {computer_score}")
        
        user_choice = get_user_choice()
        computer_choice = get_computer_choice()
        
        print(f"\nYou chose: **{user_choice.upper()}**")
        print(f"The computer chose: **{computer_choice.upper()}**")
        
        winner = determine_winner(user_choice, computer_choice)
        
