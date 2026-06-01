# miniterminplanerr

#from tkinter import*
import tkinter as tk
from datetime import datetime

DatumUhrzeitHeute = datetime.now()
DatumHeute = DatumUhrzeitHeute.strftime("%W.%m.%Y, %H:%M")

Hauptfenster=Tk()
Hauptfenster.title("Terminplaner")            
Hauptfenster.geometry("300x200")




Jahr=Label(master=Hauptfenster, bg='#FFCFC9', text='Jahr')
Jahr.grid(row=5, column=7, padx='5', pady='5')



Hauptfenster.mainloop()
