Y'all might want a resource on how to make a model. I've provided a sample below.
```json
{
  "name": "name-version-parameters (how many billion)"
  "rules": {
      "hello|hi|hey": [
          "Hello! How can I help?",
          "Why hello there!"
      ],
      "i need (.*)": [
          "Why do you need {0}?" # ({0} is the way to get Eliza to repeat your (.*) statement after "i need")
          "Do you NEED it or do you want it?"
      ]
  },
  "default_responses": [
    # Now if Eliza doesn't understand a statement, here's what she says (neutral)
    "Tell me more..."
    "Interesting."
  ]
}
```
---
So... that's all! Make sure you tag it as `.elz` code, otherwise Eliza Core won't recognize it.
Get your model featured [here](https://github.com/Gabyface910/eliza/discussions/1).