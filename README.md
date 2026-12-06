# REPAIRREUSE-PRODUCT-REPAIR-AND-REUSE-FINDER
import tkinter as tk
from tkinter import messagebox
import mysql.connector
import hashlib


# =====================================================
# DATABASE CONNECTION
# =====================================================

def connect_database():
    return mysql.connector.connect(
        host="localhost",
        user="root",
        password="Vinay@1234",
        database="repairreusefinder"
    )


# =====================================================
# PASSWORD HASH
# =====================================================

def hash_password(password):
    return hashlib.sha256(password.encode()).hexdigest()


# =====================================================
# MAIN WINDOW
# =====================================================

root = tk.Tk()
root.title("RepairReuse - Product Repair & Reuse Finder")
root.geometry("900x600")
root.resizable(False, False)

current_user = None


# =====================================================
# CLEAR WINDOW
# =====================================================

def clear_window():
    for widget in root.winfo_children():
        widget.destroy()


# =====================================================
# REGISTRATION
# =====================================================

def register_user():

    name = name_entry.get()
    email = email_entry.get()
    password = password_entry.get()
    confirm = confirm_entry.get()

    if name == "" or email == "" or password == "":
        messagebox.showwarning(
            "Warning",
            "Please fill all fields"
        )
        return

    if password != confirm:
        messagebox.showerror(
            "Error",
            "Passwords do not match"
        )
        return

    try:
        db = connect_database()
        cursor = db.cursor()

        hashed = hash_password(password)

        query = """
        INSERT INTO users (name, email, password)
        VALUES (%s, %s, %s)
        """

        cursor.execute(
            query,
            (name, email, hashed)
        )

        db.commit()

        cursor.close()
        db.close()

        messagebox.showinfo(
            "Success",
            "Registration successful!"
        )

        show_login()

    except mysql.connector.IntegrityError:
        messagebox.showerror(
            "Error",
            "Email already registered"
        )

    except mysql.connector.Error as e:
        messagebox.showerror(
            "Database Error",
            str(e)
        )


# =====================================================
# LOGIN
# =====================================================

def login_user():

    global current_user

    email = login_email.get()
    password = login_password.get()

    if email == "" or password == "":
        messagebox.showwarning(
            "Warning",
            "Please enter email and password"
        )
        return

    try:
        db = connect_database()
        cursor = db.cursor()

        hashed = hash_password(password)

        query = """
        SELECT name, email
        FROM users
        WHERE email = %s AND password = %s
        """

        cursor.execute(
            query,
            (email, hashed)
        )

        user = cursor.fetchone()

        cursor.close()
        db.close()

        if user:

            current_user = user

            messagebox.showinfo(
                "Login Successful",
                "Welcome to RepairReuse!"
            )

            show_dashboard()

        else:

            messagebox.showerror(
                "Login Failed",
                "Invalid email or password"
            )

    except mysql.connector.Error as e:

        messagebox.showerror(
            "Database Error",
            str(e)
        )


# =====================================================
# LOGIN PAGE
# =====================================================

def show_login():

    clear_window()

    # Header
    header = tk.Frame(
        root,
        bg="#1f6f54",
        height=100
    )
    header.pack(fill="x")

    title = tk.Label(
        header,
        text="RepairReuse",
        bg="#1f6f54",
        fg="white",
        font=("Arial", 30, "bold")
    )
    title.pack(pady=25)

    # Login box
    box = tk.Frame(
        root,
        bg="white",
        bd=2,
        relief="groove"
    )
    box.place(
        x=250,
        y=150,
        width=400,
        height=370
    )

    tk.Label(
        box,
        text="Login",
        font=("Arial", 24, "bold"),
        bg="white"
    ).pack(pady=20)

    tk.Label(
        box,
        text="Email",
        font=("Arial", 12),
        bg="white"
    ).pack(anchor="w", padx=50)

    global login_email

    login_email = tk.Entry(
        box,
        font=("Arial", 12),
        width=30
    )
    login_email.pack(pady=5)

    tk.Label(
        box,
        text="Password",
        font=("Arial", 12),
        bg="white"
    ).pack(anchor="w", padx=50)

    global login_password

    login_password = tk.Entry(
        box,
        font=("Arial", 12),
        width=30,
        show="*"
    )
    login_password.pack(pady=5)

    tk.Button(
        box,
        text="LOGIN",
        font=("Arial", 12, "bold"),
        bg="#1f6f54",
        fg="white",
        width=25,
        command=login_user
    ).pack(pady=20)

    tk.Label(
        box,
        text="Don't have an account?",
        bg="white",
        font=("Arial", 10)
    ).pack()

    tk.Button(
        box,
        text="Create Account",
        bg="white",
        fg="#1f6f54",
        bd=0,
        font=("Arial", 10, "bold"),
        command=show_register
    ).pack()


# =====================================================
# REGISTRATION PAGE
# =====================================================

def show_register():

    clear_window()

    header = tk.Frame(
        root,
        bg="#1f6f54",
        height=90
    )
    header.pack(fill="x")

    tk.Label(
        header,
        text="RepairReuse - Registration",
        bg="#1f6f54",
        fg="white",
        font=("Arial", 25, "bold")
    ).pack(pady=25)

    box = tk.Frame(
        root,
        bg="white",
        bd=2,
        relief="groove"
    )

    box.place(
        x=230,
        y=120,
        width=440,
        height=440
    )

    tk.Label(
        box,
        text="Create Account",
        font=("Arial", 22, "bold"),
        bg="white"
    ).pack(pady=15)

    tk.Label(
        box,
        text="Name",
        bg="white",
        font=("Arial", 11)
    ).pack()

    global name_entry

    name_entry = tk.Entry(
        box,
        width=32,
        font=("Arial", 11)
    )
    name_entry.pack(pady=5)

    tk.Label(
        box,
        text="Email",
        bg="white",
        font=("Arial", 11)
    ).pack()

    global email_entry

    email_entry = tk.Entry(
        box,
        width=32,
        font=("Arial", 11)
    )
    email_entry.pack(pady=5)

    tk.Label(
        box,
        text="Password",
        bg="white",
        font=("Arial", 11)
    ).pack()

    global password_entry

    password_entry = tk.Entry(
        box,
        width=32,
        font=("Arial", 11),
        show="*"
    )
    password_entry.pack(pady=5)

    tk.Label(
        box,
        text="Confirm Password",
        bg="white",
        font=("Arial", 11)
    ).pack()

    global confirm_entry

    confirm_entry = tk.Entry(
        box,
        width=32,
        font=("Arial", 11),
        show="*"
    )
    confirm_entry.pack(pady=5)

    tk.Button(
        box,
        text="REGISTER",
        width=25,
        bg="#1f6f54",
        fg="white",
        font=("Arial", 11, "bold"),
        command=register_user
    ).pack(pady=15)

    tk.Button(
        box,
        text="Back to Login",
        bg="white",
        fg="#1f6f54",
        bd=0,
        command=show_login
    ).pack()


# =====================================================
# DASHBOARD
# =====================================================

def show_dashboard():

    clear_window()

    # Top bar
    top = tk.Frame(
        root,
        bg="#1f6f54",
        height=80
    )
    top.pack(fill="x")

    tk.Label(
        top,
        text="RepairReuse",
        bg="#1f6f54",
        fg="white",
        font=("Arial", 25, "bold")
    ).pack(side="left", padx=30, pady=20)

    tk.Button(
        top,
        text="Logout",
        bg="white",
        fg="#1f6f54",
        font=("Arial", 10, "bold"),
        command=logout
    ).pack(side="right", padx=30)

    # Welcome
    tk.Label(
        root,
        text="Welcome to RepairReuse!",
        font=("Arial", 28, "bold")
    ).pack(pady=(50, 10))

    if current_user:
        tk.Label(
            root,
            text="Hello, " + current_user[0],
            font=("Arial", 16)
        ).pack()

    tk.Label(
        root,
        text="Product Repair & Reuse Finder",
        font=("Arial", 14)
    ).pack(pady=10)

    # Cards
    card_frame = tk.Frame(root)
    card_frame.pack(pady=40)

    create_card(
        card_frame,
        "🔧",
        "Repair Services",
        "Find nearby repair services"
    ).grid(row=0, column=0, padx=15)

    create_card(
        card_frame,
        "♻",
        "Reuse Products",
        "Find reusable products"
    ).grid(row=0, column=1, padx=15)

    create_card(
        card_frame,
        "📍",
        "Locations",
        "Find services near you"
    ).grid(row=0, column=2, padx=15)

# =====================================================
# DASHBOARD CARDS
# =====================================================

def create_card(parent, icon, title, description):

    card = tk.Frame(
        parent,
        width=220,
        height=150,
        bg="white",
        bd=2,
        relief="groove"
    )

    card.pack_propagate(False)

    tk.Label(
        card,
        text=icon,
        font=("Arial", 30),
        bg="white"
    ).pack(pady=5)

    tk.Label(
        card,
        text=title,
        font=("Arial", 14, "bold"),
        bg="white"
    ).pack()

    tk.Label(
        card,
        text=description,
        font=("Arial", 9),
        bg="white"
    ).pack(pady=5)

    return card


# =====================================================
# LOGOUT
# =====================================================

def logout():

    global current_user

    current_user = None

    messagebox.showinfo(
        "Logout",
        "You have been logged out."
    )

    show_login()


# =====================================================
# START APPLICATION
# =====================================================

show_login()

root.mainloop()
