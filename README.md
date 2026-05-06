import { useState } from "react";

const flashcards = [ { question: "What is the temperature danger zone?", answer: "41°F – 135°F" }, { question: "How long should you wash your hands?", answer: "20 seconds" }, { question: "Most common cause of foodborne illness?", answer: "Norovirus" }, { question: "Cold holding temperature?", answer: "41°F or lower" }, { question: "Hot holding temperature?", answer: "135°F or higher" }, { question: "Reheat temperature?", answer: "165°F" }, { question: "Is ice considered food?", answer: "Yes" }, { question: "When must a worker be excluded?", answer: "Vomiting or diarrhea" }, { question: "3-compartment sink steps?", answer: "Wash → Rinse → Sanitize" }, { question: "Top Starbucks allergen?", answer: "Milk" } ];

export default function FlashcardApp() { const [index, setIndex] = useState(0); const [showAnswer, setShowAnswer] = useState(false);

const nextCard = () => { setIndex((prev) => (prev + 1) % flashcards.length); setShowAnswer(false); };

const prevCard = () => { setIndex((prev) => (prev - 1 + flashcards.length) % flashcards.length); setShowAnswer(false); };

return ( <div className="flex flex-col items-center justify-center min-h-screen bg-gray-100 p-4"> <h1 className="text-2xl font-bold mb-6">ServSafe Flashcards</h1>

<div
    className="w-full max-w-md h-64 bg-white rounded-2xl shadow-lg flex items-center justify-center text-center p-6 cursor-pointer"
    onClick={() => setShowAnswer(!showAnswer)}
  >
    <p className="text-lg">
      {showAnswer ? flashcards[index].answer : flashcards[index].question}
    </p>
  </div>

  <p className="mt-4 text-sm text-gray-500">(Tap card to flip)</p>

  <div className="flex gap-4 mt-6">
    <button
      onClick={prevCard}
      className="px-4 py-2 bg-gray-300 rounded-xl"
    >
      Previous
    </button>
    <button
      onClick={nextCard}
      className="px-4 py-2 bg-blue-500 text-white rounded-xl"
    >
      Next
    </button>
  </div>

  <p className="mt-4 text-sm text-gray-600">
    Card {index + 1} of {flashcards.length}
  </p>
</div>

); }
