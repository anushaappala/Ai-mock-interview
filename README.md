
# AI Powered Mock Interview – Hack2Hire

difficulty = "EASY"
score = 0

def ask_question(level):
    questions = {
        "EASY": "What is Java?",
        "MEDIUM": "Explain Spring Boot",
        "HARD": "Design a scalable REST API"
    }
    return questions[level]

def evaluate(answer, time_taken):
    score = 50
    if len(answer) > 20:
        score += 20
    if time_taken <= 60:
        score += 10
    return score

def interview():
    global difficulty, score
    score += evaluate("sample answer", 45)
    if score > 60:
        difficulty = "MEDIUM"
    score += evaluate("sample answer", 50)
    return "Strong" if score >= 120 else "Average"

print(interview())
