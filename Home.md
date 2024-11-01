import random
class Student:
    def __init__(self, n, in_m=100):
        self.n = n
        self.m = in_m
        self.sth = 4
        self.whs = 0
    def e_m(self):
        e = random.randint(10, 50)
        self.m += e
        self.whs += 1
        print(f"{self.n} поработал и заработал {e}$. Сейчас у него есть: {self.m}$.")
    def stt(self):
        st = 1
        self.sth += st
        print(f"{self.n} учится. У него {self.sth} часов учебы.")
    def b(self):
        s = random.randint(5, 20)
        self.m -= s
        print(f"{self.n} отдыхает и тратит {s}$ на всякую ерунду. Остаток денег: {self.m}$.")
        if self.m < 50:
            print(f"Осталось меньше половины, нужно устроиться работу.")
            self.e_m()
    def y(self):
        for mo in range(12):
            print(f"\nМесяц {mo + 1}:")
            if self.m < 10:
                self.e_m()
            elif self.sth < 8:
                self.stt()
            else:
                self.b()
student = Student("Жуманов Даниил")
student.y()