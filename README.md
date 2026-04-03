import tkinter as tk
from tkinter import filedialog
import subprocess  # Fixed: Import subprocess directly
import platform

# --- 1. INITIAL SETUP ---
root = tk.Tk()
root.title("Network Command Utility")

# Define these as None first so they exist in the global scope
url_entry = None
command_textbox = None

# --- 2. THE DO_COMMAND FUNCTION ---
def do_command(command):
    # Ensure we are using the widgets created in the main block
    global command_textbox, url_entry
    
    # Get the domain from the entry box
    url_val = url_entry.get().strip()
    
    # Requirement: Default to localhost if empty
    if not url_val:
        url_val = "127.0.0.1"
    
    # Clear textbox and show status
    command_textbox.delete(1.0, tk.END)
    command_textbox.insert(tk.END, f"Running {command} on {url_val}...\n")
    command_textbox.update()

    # Handle OS differences (Windows 'tracert' vs Mac/Linux 'traceroute')
    current_os = platform.system().lower()
    
    if command == "ping":
        exec_cmd = ["ping", "-c", "4", url_val] if current_os != "windows" else ["ping", url_val]
    elif command == "tracert":
        exec_cmd = ["traceroute", url_val] if current_os != "windows" else ["tracert", url_val]
    else: # nslookup
        exec_cmd = ["nslookup", url_val]

    # Execute and stream output
    try:
        # We use list format for exec_cmd to avoid shell=True security risks
        process = subprocess.Popen(exec_cmd, stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True, bufsize=1)
        
        for line in process.stdout:
            command_textbox.insert(tk.END, line)
            command_textbox.update()
        process.stdout.close()
    except Exception as e:
        command_textbox.insert(tk.END, f"\nSYSTEM ERROR: {str(e)}\nMake sure the command exists on your OS.")

# --- 3. THE SAVE FUNCTION ---
def mSave():
    filename = filedialog.asksaveasfilename(defaultextension='.txt',
                                             filetypes=(('Text files', '*.txt'), ('All files', '*.*')))
    if filename:
        with open(filename, mode='w') as file:
            text_to_save = command_textbox.get("1.0", tk.END)
            file.write(text_to_save)

# --- 4. GUI LAYOUT ---
# Create the Frame first
frame = tk.Frame(root, padx=20, pady=20)
frame.pack()

# URL Entry
tk.Label(frame, text="Enter Target Domain:", font=("Arial", 10, "bold")).pack()
url_entry = tk.Entry(frame, width=50)
url_entry.pack(pady=5)

# Buttons
tk.Button(frame, text="Ping", width=25, command=lambda: do_command("ping")).pack(pady=2)
tk.Button(frame, text="Traceroute", width=25, command=lambda: do_command("tracert")).pack(pady=2)
tk.Button(frame, text="NSLookup", width=25, command=lambda: do_command("nslookup")).pack(pady=2)

# Text Box
command_textbox = tk.Text(frame, height=15, width=70, bg="#eeeeee")
command_textbox.pack(pady=10)

# Save Button
tk.Button(frame, text="Save Results to File", width=25, bg="lightblue", command=mSave).pack(pady=5)

root.mainloop()  
