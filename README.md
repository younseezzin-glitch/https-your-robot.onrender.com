from flask import Flask, render_template

app = Flask(__name__)

@app.route("/")
def home():
    return """
    <html>
        <head>
            <title>الروبوت الافتراضي الآمن</title>
            <meta charset="utf-8">
        </head>
        <body style="font-family: Arial; text-align: center; margin-top: 50px;">
            <h1>🤖 مرحبًا بك</h1>
            <p>هذا روبوت افتراضي تجريبي يهدف إلى المساعدة والحماية.</p>
            <p>المشروع في مرحلة تجريبية.</p>
        </body>
    </html>
    """

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
