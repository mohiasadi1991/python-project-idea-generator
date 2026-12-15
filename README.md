import random
import json
from pathlib import Path
from datetime import datetime

IDEAS = [
  {
      "title": "Markdown Previewer",
      "difficulty": "Beginner",
      "description": "Create a tool that converts Markdown text into HTML.",
      "features": ["Read Markdown files", "Convert headings", "Export HTML"]
  },
  {
      "title": "Library Seat Manager",
      "difficulty": "Intermediate",
      "description": "Manage study seats and reservations in a library.",
      "features": ["Add seats", "Reserve seats", "View availability"]
  },
  {
      "title": "Command Line Calculator",
      "difficulty": "Beginner",
      "description": "Build a calculator with a history of calculations.",
      "features": ["Basic operations", "Calculation history", "Clear history"]
  },
  {
      "title": "File Checksum Tool",
      "difficulty": "Intermediate",
      "description": "Calculate file hashes to verify file integrity.",
      "features": ["SHA-256 hashes", "Compare files", "Save reports"]
  },
  {
      "title": "Personal Goal Tracker",
      "difficulty": "Beginner",
      "description": "Track personal goals and monitor their progress.",
      "features": ["Create goals", "Update progress", "View completed goals"]
  },
  {
      "title": "Quiz Question Manager",
      "difficulty": "Intermediate",
      "description": "Create and organize custom quiz questions.",
      "features": ["Add questions", "Create categories", "Export quizzes"]
  },
  {
      "title": "Log File Analyzer",
      "difficulty": "Advanced",
      "description": "Analyze text log files and summarize their contents.",
      "features": ["Count log levels", "Find keywords", "Generate reports"]
  },
  {
      "title": "Recipe Shopping List",
      "difficulty": "Beginner",
      "description": "Create shopping lists based on saved recipes.",
      "features": ["Save ingredients", "Build shopping lists", "Check items"]
  },
  {
      "title": "Typing Speed Tester",
      "difficulty": "Intermediate",
      "description": "Measure typing speed and accuracy.",
      "features": ["Timed tests", "Calculate WPM", "Track results"]
  },
  {
      "title": "JSON Data Explorer",
      "difficulty": "Advanced",
      "description": "Explore and summarize structured JSON files.",
      "features": ["Load JSON", "Search keys", "Display statistics"]
  }
]

HISTORY_FILE = Path("idea_history.json")


def load_history():
  if not HISTORY_FILE.exists():
      return []

  try:
      data = json.loads(HISTORY_FILE.read_text(encoding="utf-8"))
      return data if isinstance(data, list) else []
  except (OSError, json.JSONDecodeError):
      return []


def save_history(history):
  HISTORY_FILE.write_text(
      json.dumps(history, indent=4, ensure_ascii=False),
      encoding="utf-8"
  )


def show_idea(idea):
  print("\n" + "=" * 45)
  print(f"Project: {idea['title']}")
  print(f"Difficulty: {idea['difficulty']}")
  print(f"\nDescription:\n{idea['description']}")
  print("\nSuggested Features:")

  for feature in idea["features"]:
      print(f"- {feature}")

  print("=" * 45)


def generate_idea(history):
  used_titles = {
      item["title"] for item in history
  }

  available = [
      idea for idea in IDEAS
      if idea["title"] not in used_titles
  ]

  if not available:
      print("\nAll ideas have been generated!")
      return

  idea = random.choice(available)
  show_idea(idea)

  history.append({
      "title": idea["title"],
      "difficulty": idea["difficulty"],
      "generated_at": datetime.now().strftime("%Y-%m-%d %H:%M")
  })

  save_history(history)


def show_history(history):
  print("\n=== Generated Ideas History ===")

  if not history:
      print("No ideas generated yet.")
      return

  for index, item in enumerate(history, start=1):
      print(
          f"{index}. {item['title']} "
          f"({item['difficulty']}) - {item['generated_at']}"
      )


def reset_history(history):
  confirm = input("Clear all history? (y/n): ").lower()

  if confirm == "y":
      history.clear()
      save_history(history)
      print("History cleared successfully!")


def main():
  history = load_history()

  while True:
      print("\n=== Python Project Idea Generator ===")
      print("1. Generate a project idea")
      print("2. View generated ideas")
      print("3. Clear history")
      print("4. Exit")

      choice = input("\nChoose an option: ").strip()

      if choice == "1":
          generate_idea(history)
      elif choice == "2":
          show_history(history)
      elif choice == "3":
          reset_history(history)
      elif choice == "4":
          print("Goodbye! Happy coding!")
          break
      else:
          print("Invalid choice. Try again.")


if __name__ == "__main__":
  main()
