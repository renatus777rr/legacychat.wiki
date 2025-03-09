# Editing Open Source

As u know, we share open source. Its in .py extension because we made Legacy Chat on the python.
In this page we will explain everything about the scripts.

# Client Open-Source
`import tkinter as tk
from tkinter import messagebox, simpledialog, scrolledtext, filedialog
import threading
import socket
import json
import time
import base64
import os
`
This line explains what modules to load: Tkinter is for GUI interface for loading messagebox, simpledialog, file dialog(to select file) and scrolling text.
Threading is for creating, managing the threads. Socket the most important for legacy chat, For web socket. Json module for managing the json files. Time module to like sleeeep for some time. Base64 u know that right? enconding. OS is a huge module for functions or managing OS functions that u loaded.
`# Default server details (will ask at startup)
SERVER_IP = "127.0.0.1"
SERVER_PORT = 12345`
This is default settings of server ip. For default settings of legacy chat is 127.0.0.1, 80. but 12345 just for fun added.

`def send_request(request):
    """
    Opens a new socket connection, sends JSON (terminated by a newline), and waits for a JSON reply.
    """
    try:
        with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
            s.connect((SERVER_IP, SERVER_PORT))
            s.sendall((json.dumps(request) + "\n").encode("utf-8"))
            data = ""
            while "\n" not in data:
                chunk = s.recv(4096).decode("utf-8")
                if not chunk:
                    break
                data += chunk
            return json.loads(data.strip())
    except Exception as e:
        return {"status": "error", "message": str(e)}`
On this line of code, its opens new socket connection and sends json to the server that we set up. And waits the json reply.

`class LegacyChatApp:
    def __init__(self, root):
        self.root = root
        self.root.title("LegacyChat")
        self.username = None
        self.buddies = {}     # buddy_username -> buddy_name mapping
        # chat_windows holds tuples: (chat_window, display_widget, entry_widget)
        self.chat_windows = {}
        self.create_login_signup()

    def create_login_signup(self):
        for widget in self.root.winfo_children():
            widget.destroy()
        frame = tk.Frame(self.root)
        frame.pack(pady=20)
        tk.Label(frame, text="Welcome to LegacyChat", font=('Helvetica', 16)).pack(pady=10)
        tk.Button(frame, text="Sign Up", command=self.signup_window, width=20).pack(pady=5)
        tk.Button(frame, text="Log In", command=self.login_window, width=20).pack(pady=5)
`

The line here is shows a window with title "LegacyChat" and this have settings until we signed up or logged. Its creates a three elements. Text, button, button. First text is welcoming to the legacy chat and two buttons for logging or signing up here.


THIS PAGE STILL UNDER EDITING SO U CAN ADD SOMETHING.