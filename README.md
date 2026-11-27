# Nova-AI-Assistant-

import datetime
import webbrowser
import urllib.parse
import requests

# Safely try importing speech and sound libraries
try:
    import speech_recognition as sr
    import pyttsx3
    HAS_SPEECH = True
except ImportError:
    HAS_SPEECH = False

# Initialize text-to-speech engine if available
engine = None
if HAS_SPEECH:
    try:
        engine = pyttsx3.init()
        engine.setProperty("rate", 175)
    except Exception as e:
        print(f"Warning: Could not initialize pyttsx3: {e}. Falling back to text-only mode.")
        engine = None

recognizer = sr.Recognizer() if HAS_SPEECH else None
reminders = []

def speak(message):
    """Output speech via audio engine if available, always printing to console."""
    print("UAK Assistant:", message)
    if engine:
        try:
            engine.say(message)
            engine.runAndWait()
        except Exception:
            pass

def listen():
    """Listen through the default microphone or fallback to keyboard input."""
    if not HAS_SPEECH or recognizer is None:
        try:
            user_input = input("You (type command): ").strip().lower()
            return user_input
        except (KeyboardInterrupt, EOFError):
            return "exit"

    try:
        import pyaudio
    except ImportError:
        try:
            user_input = input("You (No PyAudio found, type command): ").strip().lower()
            return user_input
        except (KeyboardInterrupt, EOFError):
            return "exit"

    with sr.Microphone() as source:
        print("Listening...")
        recognizer.adjust_for_ambient_noise(source, duration=0.5)
        try:
            audio = recognizer.listen(source, timeout=5, phrase_time_limit=8)
            return recognizer.recognize_google(audio).lower()
        except sr.WaitTimeoutError:
            speak("I did not hear anything. Please try again.")
        except sr.UnknownValueError:
            speak("Sorry, I could not understand that.")
        except sr.RequestError:
            speak("Speech recognition service is unavailable.")
    return ""

def get_weather(city):
    """Get current weather from Open-Meteo without an API key."""
    try:
        geo_url = "https://geocoding-api.open-meteo.com/v1/search"
        geo = requests.get(geo_url, params={"name": city, "count": 1}, timeout=10)
        geo.raise_for_status()
        places = geo.json().get("results", [])
        if not places:
            return f"I could not find {city}."

        place = places[0]
        weather_url = "https://api.open-meteo.com/v1/forecast"

        response = requests.get(
            weather_url,
            params={
                "latitude": place["latitude"],
                "longitude": place["longitude"],
                "current": "temperature_2m,relative_humidity_2m,wind_speed_10m",
            },
            timeout=10,
        )
        response.raise_for_status()
        current = response.json()["current"]

        return (
            f"Current weather in {place['name']}: "
            f"{current['temperature_2m']} degrees Celsius, "
            f"humidity {current['relative_humidity_2m']} percent, "
            f"wind speed {current['wind_speed_10m']} kilometers per hour."
        )

    except requests.RequestException:
        return "I could not connect to the weather service."

def handle_command(command):
    if not command:
        return True

    if "time" in command:
        speak("The time is " + datetime.datetime.now().strftime("%I:%M %p"))

    elif "date" in command or "today" in command:
        speak("Today is " + datetime.datetime.now().strftime("%A, %d %B %Y"))

    elif command.startswith("weather"):
        city = command.replace("weather", "", 1).replace("in", "", 1).strip()
        if not city:
            speak("Please say a city, for example weather in Islamabad.")
        else:
            speak(get_weather(city))

    elif command.startswith("search"):
        query = command.replace("search", "", 1).strip()
        if query:
            try:
                webbrowser.open(
                    "https://www.google.com/search?q=" + urllib.parse.quote(query)
                )
                speak("Here are the search results.")
            except Exception:
                speak("Unable to open web browser in this environment.")
        else:
            speak("What should I search for?")

    elif command.startswith("remind me"):
        reminder = command.replace("remind me", "", 1).strip()
        if reminder:
            reminders.append(reminder)
            speak("Reminder saved: " + reminder)
        else:
            speak("Please say the reminder after the words remind me.")

    elif "show reminders" in command:
        speak(
            "You have no reminders."
            if not reminders
            else "Your reminders are: " + "; ".join(reminders)
        )

    elif command in ("exit", "quit", "stop", "goodbye") or "stop assistant" in command:
        speak("Goodbye! Have a nice day.")
        return False

    else:
        speak(
            "I am UAK Assistant. I can tell time and date, "
            "search the web, check weather, and save reminders."
        )

    return True

def main():
    speak("Hello! I am UAK Assistant. Say a command, or say exit to stop.")

    running = True
    while running:
        command = listen()
        running = handle_command(command)

if __name__ == "__main__":
    main()
