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

# THIS PAGE WILL UPDATE SOON! STILL MAKING THIS