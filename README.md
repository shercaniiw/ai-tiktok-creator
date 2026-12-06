# ai-tiktok-creator
: AI-powered TikTok video creation and automation.

"""
AI TikTok Creator
An open-source tool for planning short-form videos.
"""

import json


def create_video_idea(topic):
    return {
        "title": f"An interesting story about {topic}",
        "topic": topic,
        "duration": "30 seconds",
        "scenes": [
            {
                "time": "0-5 seconds",
                "description": "Create an interesting opening hook."
            },
            {
                "time": "5-20 seconds",
                "description": "Tell the main part of the story."
            },
            {
                "time": "20-30 seconds",
                "description": "End with a memorable conclusion."
            }
        ]
    }


def main():
    print("AI TikTok Creator")
    topic = input("Enter your video topic: ")

    idea = create_video_idea(topic)

    print("\nYour video plan:")
    print(json.dumps(idea, indent=4))


if __name__ == "__main__":
    main()
    
