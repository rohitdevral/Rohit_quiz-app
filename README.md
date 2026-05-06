const quizData = [
    {
        question: "What is the capital of France?",
        options: ["London", "Berlin", "Paris", "Madrid"],
        answer: "Paris"
    },
    {
        question: "Which language runs in a web browser?",
        options: ["Java", "C", "Python", "JavaScript"],
        answer: "JavaScript"
    },
    {
        question: "What does CSS stand for?",
        options: ["Central Style Sheets", "Cascading Style Sheets", "Cascading Simple Sheets", "Cars SUVs Sailboats"],
        answer: "Cascading Style Sheets"
    }
];

function startQuiz(questions) {
    let score = 0;

    questions.forEach((q, index) => {
        // In a real app, this would be a UI interaction
        const userAnswer = prompt(`${index + 1}. ${q.question}\nOptions: ${q.options.join(", ")}`);

        if (userAnswer && userAnswer.toLowerCase() === q.answer.toLowerCase()) {
            alert("Correct! 🎉");
            score++;
        } else {
            alert(`Wrong! The correct answer was: ${q.answer}`);
        }
    });

    console.log(`Quiz Finished! Final Score: ${score}/${questions.length}`);
    alert(`Quiz Finished! Your score is ${score} out of ${questions.length}`);
}

// To run it:
// startQuiz(quizData);
# Rohit_quiz-app
