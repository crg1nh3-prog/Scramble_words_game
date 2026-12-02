import random
import os
from http.server import BaseHTTPRequestHandler, HTTPServer
from urllib.parse import urlparse, parse_qs

words = [
    "umbrella", "mountain", "passport", "chocolate", "adventure",
    "calendar", "keyboard", "elephant", "breakfast", "sandwich",
    "festival", "universe", "vacation", "treasure", "whisper",
    "penguin", "diamond"
]

def pick_new_word():
    word = random.choice(words)
    letters = list(word)
    scrambled = word
    while scrambled == word:
        random.shuffle(letters)
        scrambled = "".join(letters)
    return word, scrambled

current_word, scrambled_word = pick_new_word()
message = "Unscramble the word below!"

class ScrambleHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        global current_word, scrambled_word, message

        # 1. Serve the background image
        if self.path == "/R9Cs2Mj.jpg":
            if os.path.exists("R9Cs2Mj.jpg"):
                self.send_response(200)
                self.send_header("Content-type", "image/jpeg")
                self.end_headers()
                with open("R9Cs2Mj.jpg", "rb") as img:
                    self.wfile.write(img.read())
            else:
                self.send_response(404)
                self.end_headers()
            return

        # 2. Handle the game logic
        parsed_url = urlparse(self.path)
        params = parse_qs(parsed_url.query)

        if "next" in params:
            current_word, scrambled_word = pick_new_word()
            message = "New word! Give it a shot."
        elif "hint" in params:
            message = f"💡 Hint: It starts with '{current_word[0].upper()}' and ends with '{current_word[-1].upper()}'!"
        elif "guess" in params:
            guess = params["guess"][0].strip().lower()
            if guess == current_word:
                message = f"🎉 Correct! The word was '{current_word.upper()}'! Click Next Word to continue."
            else:
                message = f"❌ Wrong! The correct word was '{current_word.upper()}'. Click Next Word to continue."

        html = f"""
        <html>
        <body style="font-family: sans-serif; text-align: center; margin-top: 80px;
                     background-image: url('/R9Cs2Mj.jpg');
                     background-size: cover;
                     background-position: center;
                     background-attachment: fixed;">
            <div style="background: rgba(225, 245, 228, 0.90); display: inline-block;
                        width: 540px; max-width: 90%;
                        padding: 60px 70px; border-radius: 20px;
                        box-shadow: 0 10px 30px rgba(0,0,0,0.35);">
                <h1 style="font-size: 36px; margin-top: 0;">🔀 Word Scramble</h1>
                <h2 style="letter-spacing: 8px; font-size: 44px; color: #1b5e20; margin: 25px 0;">{scrambled_word.upper()}</h2>
                <p style="font-size: 20px;">{message}</p>
                <form method="GET" action="/" style="margin-top: 25px;">
                    <input type="text" name="guess" placeholder="Type your answer..." required autofocus
                           style="font-size: 18px; padding: 10px 14px; border-radius: 8px; border: 1px solid #ccc; width: 65%;">
                    <button type="submit" style="font-size: 18px; padding: 10px 20px; border-radius: 8px; cursor: pointer;">Check</button>
                </form>
                <br>
                <a href="/?hint=1"><button style="font-size: 16px; padding: 10px 18px; border-radius: 8px; cursor: pointer; margin-right: 10px;">💡 Hint</button></a>
                <a href="/?next=1"><button style="font-size: 16px; padding: 10px 18px; border-radius: 8px; cursor: pointer; margin-right: 10px;">➡️ Next Word</button></a>
                <a href="/?next=1"><button style="font-size: 16px; padding: 10px 18px; border-radius: 8px; cursor: pointer;">⏭️ Skip Word</button></a>
            </div>
        </body>
        </html>
        """

        self.send_response(200)
        self.send_header("Content-type", "text/html; charset=utf-8")
        self.end_headers()
        self.wfile.write(html.encode("utf-8"))

print("Word Scramble running! Open http://localhost:8081 in your browser...")
HTTPServer(("localhost", 8081), ScrambleHandler).serve_forever()
