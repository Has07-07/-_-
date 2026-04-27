import tkinter as tk
from tkinter import ttk, messagebox
import json
import os
import subprocess
from datetime import datetime

class WeatherDiary:
    def __init__(self, root):
        self.root = root
        self.root.title("Weather Diary")
        self.data_file = "weather_data.json"
        self.load_data()
        self.create_widgets()

    def create_widgets(self):
        # Поле для даты
        ttk.Label(self.root, text="Дата (ГГГГ-ММ-ДД):").grid(row=0, column=0, padx=5, pady=5, sticky="w")
        self.date_entry = ttk.Entry(self.root)
        self.date_entry.grid(row=0, column=1, padx=5, pady=5)

        # Поле для температуры
        ttk.Label(self.root, text="Температура (°C):").grid(row=1, column=0, padx=5, pady=5, sticky="w")
        self.temp_entry = ttk.Entry(self.root)
        self.temp_entry.grid(row=1, column=1, padx=5, pady=5)

        # Поле для описания погоды
        ttk.Label(self.root, text="Описание погоды:").grid(row=2, column=0, padx=5, pady=5, sticky="w")
        self.desc_entry = ttk.Entry(self.root)
        self.desc_entry.grid(row=2, column=1, padx=5, pady=5)

        # Выпадающий список для осадков
        ttk.Label(self.root, text="Осадки:").grid(row=3, column=0, padx=5, pady=5, sticky="w")
        self.precip_var = tk.StringVar(value="Нет")
        ttk.Combobox(self.root, textvariable=self.precip_var,
                   values=["Да", "Нет"]).grid(row=3, column=1, padx=5, pady=5)

        # Кнопка добавления записи
        ttk.Button(self.root, text="Добавить запись",
                 command=self.add_record).grid(row=4, column=0, columnspan=2, pady=10)

        # Таблица для отображения записей
        self.tree = ttk.Treeview(self.root, columns=("Date", "Temp", "Desc", "Precip"),
                              show="headings", height=10)
        self.tree.heading("Date", text="Дата")
        self.tree.heading("Temp", text="Температура")
        self.tree.heading("Desc", text="Описание")
        self.tree.heading("Precip", text="Осадки")
        self.tree.grid(row=5, column=0, columnspan=2, padx=5, pady=5)

        # Кнопки фильтрации и сохранения
        ttk.Button(self.root, text="Фильтровать по дате",
                 command=self.filter_records).grid(row=6, column=0, pady=5)
        ttk.Button(self.root, text="Сохранить в JSON",
                 command=self.save_data).grid(row=6, column=1, pady=5)
        ttk.Button(self.root, text="Закоммитить в Git",
                 command=self.commit_to_git).grid(row=7, column=0, columnspan=2, pady=5)

        self.refresh_table()
