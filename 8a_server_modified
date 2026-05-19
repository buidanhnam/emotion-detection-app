"""Flask server for the emotion detection application."""

from flask import Flask, request

from EmotionDetection import emotion_detector

app = Flask("Emotion Detector")


@app.route("/emotionDetector")
def sent_analyzer():
    """Analyze the provided text and return detected emotions."""
    text_to_analyze = request.args.get("textToAnalyze", "")
    response = emotion_detector(text_to_analyze)
    if response["dominant_emotion"] is None:
        return "Invalid text! Please try again!", 400
    return str(response)


@app.route("/")
def render_index_page():
    """Return a basic status message for the application root."""
    return "Emotion Detection application is running."


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
