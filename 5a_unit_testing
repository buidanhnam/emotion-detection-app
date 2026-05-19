import unittest

from EmotionDetection import emotion_detector


class EmotionDetectionTests(unittest.TestCase):
    def test_emotion_detector_returns_expected_shape(self):
        result = emotion_detector("I am very happy today.")

        self.assertEqual(
            set(result.keys()),
            {
                "anger",
                "disgust",
                "fear",
                "joy",
                "sadness",
                "dominant_emotion",
            },
        )
        self.assertEqual(result["dominant_emotion"], "joy")


if __name__ == "__main__":
    unittest.main()
