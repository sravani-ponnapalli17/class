# class
#privare access modifier
class Emp:
    def __init__(self, name, salary):
        self.name = name
        self._salary = salary

e = Emp('it', 10000)

print('Salary:', e._salary)
print("name",e.name)
