import os
import requests
import subprocess
import time
import tkinter as tk
from tkinter import scrolledtext, messagebox
from gtts import gTTS
import threading

class NovaX_GodMode:
    def __init__(self):
        self.root = tk.Tk()
        self.root.title("🔥 NOVA X GOD MODE v3.0 - Future Level Auto Video Editor")
        self.root.geometry("1350x900")
        self.root.configure(bg="#0a0a0a")

        tk.Label(self.root, text="🔥 NOVA X GOD MODE", font=("Arial", 28, "bold"), fg="#00ff9d", bg="#0a0a0a").pack(pady=15)
        tk.Label(self.root, text="Bulk Auto Edit • Sentence Smart Sync • B-Roll + AI Scenes • Zero Cost", 
                 font=("Arial", 12), fg="#aaaaaa", bg="#0a0a0a").pack()

        mode_frame = tk.Frame(self.root, bg="#0a0a0a")
        mode_frame.pack(pady=10)
        self.mode_var = tk.StringVar(value="images_voice")
        tk.Radiobutton(mode_frame, text="🟢 Avatar + B-Rolls", variable=self.mode_var, value="avatar_broll", bg="#0a0a0a", fg="#00ff9d").pack(side="left", padx=20)
        tk.Radiobutton(mode_frame, text="🔵 Images + Voice (Documentary/Faceless)", variable=self.mode_var, value="images_voice", bg="#0a0a0a", fg="#00ff9d").pack(side="left", padx=20)

        tk.Label(self.root, text="📝 Script / Description (Har sentence smart B-roll ke liye):", fg="white", bg="#0a0a0a", font=("Arial", 12)).pack(anchor="w", padx=30)
        self.script_area = scrolledtext.ScrolledText(self.root, height=12, bg="#111111", fg="#00ff9d", font=("Consolas", 12))
        self.script_area.pack(padx=30, pady=10, fill="both", expand=True)

        ctrl = tk.Frame(self.root, bg="#0a0a0a")
        ctrl.pack(padx=30, pady=10, fill="x")

        tk.Label(ctrl, text="🌍 Voice Language:", bg="#0a0a0a", fg="white").pack(side="left")
        self.lang_var = tk.StringVar(value="hi")
        for name, code in [("Hindi", "hi"), ("English", "en"), ("Spanish", "es"), ("Custom", "custom")]:
            tk.Radiobutton(ctrl, text=name, variable=self.lang_var, value=code, bg="#0a0a0a", fg="#00ff9d").pack(side="left", padx=10)

        self.custom_lang = tk.Entry(ctrl, width=10, bg="#222", fg="white")
        self.custom_lang.pack(side="left", padx=5)

        self.music_var = tk.BooleanVar(value=True)
        tk.Checkbutton(ctrl, text="🎵 Background Music", variable=self.music_var, bg="#0a0a0a", fg="#00ff9d").pack(side="left", padx=20)

        self.btn = tk.Button(self.root, text="🚀 START BULK AUTO EDITING (NOVA X Style)", font=("Arial", 16, "bold"),
                             bg="#00ff9d", fg="black", height=3, command=self.start_nova_x)
        self.btn.pack(pady=20, padx=30, fill="x")

        self.status = tk.Label(self.root, text="Ready — Sentence by Sentence Smart Sync + B-Roll", fg="#00ff9d", bg="#0a0a0a", font=("Arial", 11))
        self.status.pack(pady=10)

        self.root.mainloop()

    def start_nova_x(self):
        script = self.script_area.get("1.0", tk.END).strip()
        if len(script) < 30:
            messagebox.showwarning("Warning", "Detailed script likho!")
            return

        lang = self.lang_var.get()
        if lang == "custom":
            lang = self.custom_lang.get().strip() or "hi"

        self.btn.config(state="disabled")
        self.status.config(text="🔥 NOVA X Mode Activated...")

        threading.Thread(target=self.build_nova_video, args=(script, lang), daemon=True).start()

    def build_nova_video(self, script, lang):
        try:
            scenes = [s.strip() for s in script.replace('।', '.').split('.') if len(s.strip()) > 5]
            voice_file = "nova_voice.mp3"

            self.update_status("🎙 Voiceover generating...")
            tts = gTTS(text=script, lang=lang)
            tts.save(voice_file)

            clips = []
            for i, scene in enumerate(scenes[:12]):
                self.update_status(f"📍 Scene {i+1}: {scene[:55]}...")

                clip = self.smart_broll(scene, i)
                if not clip:
                    clip = self.ai_scene_fallback(scene, i)

                clips.append(clip)
                time.sleep(1)

            self.update_status("✂️ Pro Editing...")
            final = self.nova_pro_edit(clips, voice_file)

            self.root.after(0, lambda: self.success_nova(final))

        except Exception as e:
            self.root.after(0, lambda: messagebox.showerror("Error", str(e)))

    def smart_broll(self, query, idx):
        try:
            url = f"https://api.pexels.com/videos/search?query={query}&per_page=1"
            headers = {"Authorization": "YOUR_PEXELS_KEY_HERE"}  # Optional
            r = requests.get(url, headers=headers, timeout=10).json()
            if r.get("videos"):
                file_url = r["videos"][0]["video_files"][0]["link"]
                fname = f"broll_{idx}.mp4"
                with open(fname, "wb") as f:
                    f.write(requests.get(file_url, timeout=20).content)
                return fname
        except:
            pass
        return None

    def ai_scene_fallback(self, prompt, idx):
        fname = f"nova_scene_{idx}.mp4"
        subprocess.run([
            'ffmpeg', '-f', 'lavfi', '-i', 'color=c=#0f0a1f:s=1280x720:d=5',
            '-vf', f"drawtext=text='{prompt[:70]}':fontcolor=white:fontsize=42:x=(w-text_w)/2:y=(h-text_h)/2:box=1:boxcolor=black@0.5",
            '-c:v', 'libx264', '-y', fname
        ], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
        return fname

    def nova_pro_edit(self, clips, voice_file):
        with open("nova_concat.txt", "w") as f:
            for c in clips:
                f.write(f"file '{c}'\n")

        final = "NOVA_X_MASTERPIECE.mp4"
        cmd = [
            'ffmpeg', '-f', 'concat', '-safe', '0', '-i', 'nova_concat.txt',
            '-i', voice_file, '-c:v', 'libx264', '-c:a', 'aac', '-shortest',
            '-vf', "zoompan=z='min(zoom+0.0018,1.5)':d=90,fade=t=in:st=0:d=1.2",
            final, '-y'
        ]
        subprocess.run(cmd, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
        return final

    def update_status(self, msg):
        self.root.after(0, lambda: self.status.config(text=msg))

    def success_nova(self, video):
        self.status.config(text=f"✅ NOVA X MASTERPIECE READY: {video}")
        self.btn.config(state="normal")
        messagebox.showinfo("Success", f"🔥 Video Ban Gaya!\nFile: {video}")

if __name__ == "__main__":
    app = NovaX_GodMode()
