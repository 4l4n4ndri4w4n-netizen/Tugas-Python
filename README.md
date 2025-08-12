# Tugas-Python
Boot Discord
import discord
from discord.ext import commands
import sqlite3

# -----------------------------
# Inisialisasi Database SQLite
# -----------------------------
conn = sqlite3.connect("tasks.db")
c = conn.cursor()
c.execute('''CREATE TABLE IF NOT EXISTS tasks (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                task TEXT NOT NULL,
                completed BOOLEAN NOT NULL DEFAULT 0
            )''')
conn.commit()

# -----------------------------
# Inisialisasi Bot
# -----------------------------
intents = discord.Intents.default()
bot = commands.Bot(command_prefix="!", intents=intents)

# -----------------------------
# Command: Tambah Tugas
# -----------------------------
@bot.command(name="addtask")
async def add_task(ctx, *, task_name: str):
    c.execute("INSERT INTO tasks (task, completed) VALUES (?, 0)", (task_name,))
    conn.commit()
    await ctx.send(f"✅ Tugas ditambahkan: **{task_name}**")

# -----------------------------
# Command: Lihat Semua Tugas
# -----------------------------
@bot.command(name="tasks")
async def list_tasks(ctx):
    c.execute("SELECT id, task, completed FROM tasks")
    rows = c.fetchall()
    if not rows:
        await ctx.send("📋 Tidak ada tugas saat ini.")
        return

    message = "**📋 Daftar Tugas:**\n"
    for row in rows:
        status = "✅" if row[2] else "❌"
        message += f"**{row[0]}**. {row[1]} [{status}]\n"
    await ctx.send(message)

# -----------------------------
# Command: Tandai Tugas Selesai
# -----------------------------
@bot.command(name="done")
async def mark_done(ctx, task_id: int):
    c.execute("UPDATE tasks SET completed = 1 WHERE id = ?", (task_id,))
    if c.rowcount == 0:
        await ctx.send("⚠️ ID tugas tidak ditemukan.")
    else:
        conn.commit()
        await ctx.send(f"✅ Tugas dengan ID **{task_id}** telah ditandai selesai.")

# -----------------------------
# Command: Hapus Tugas
# -----------------------------
@bot.command(name="deltask")
async def delete_task(ctx, task_id: int):
    c.execute("DELETE FROM tasks WHERE id = ?", (task_id,))
    if c.rowcount == 0:
        await ctx.send("⚠️ ID tugas tidak ditemukan.")
    else:
        conn.commit()
        await ctx.send(f"🗑️ Tugas dengan ID **{task_id}** telah dihapus.")

# -----------------------------
# Bot Siap
# -----------------------------
@bot.event
async def on_ready():
    print(f"✅ Bot {bot.user} sudah online!")

# Jalankan Bot (Ganti TOKEN dengan token bot Anda)
bot.run("YOUR_DISCORD_BOT_TOKEN")

