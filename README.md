
number = int(input("Enter a number: "))

print("Multiplication Table of", number)

for i in range(1, 11):
    print(number, "x", i, "=", number * i)

names = []
marks = []

for i in range(10):
    name = input("Enter student name: ")
    mark = int(input("Enter student mark: "))
    names.append(name)
    marks.append(mark)

topper = marks.index(max(marks))
lowest = marks.index(min(marks))
average = sum(marks) / len(marks)

print("\nTopper:", names[topper], max(marks))
print("Lowest Scorer:", names[lowest], min(marks))
print("Class Average:", average)

count = 0
for mark in marks:
    if mark > average:
        count += 1

print("Students above average:", count)

names = []
marks = []

for i in range(10):
    name = input("Enter student name: ")
    mark = int(input("Enter student mark: "))
    names.append(name)
    marks.append(mark)

topper = marks.index(max(marks))
lowest = marks.index(min(marks))
average = sum(marks) / len(marks)

print("\nTopper:", names[topper], max(marks))
print("Lowest Scorer:", names[lowest], min(marks))
print("Class Average:", average)

count = 0
for mark in marks:
    if mark > average:
        count += 1

print("Students above average:", count)

names = []
marks = []

for i in range(10):
    name = input("Enter student name: ")
    mark = int(input("Enter student mark: "))
    names.append(name)
    marks.append(mark)

topper = marks.index(max(marks))
lowest = marks.index(min(marks))
average = sum(marks) / len(marks)

print("\nTopper:", names[topper], max(marks))
print("Lowest Scorer:", names[lowest], min(marks))
print("Class Average:", average)

count = 0
for mark in marks:
    if mark > average:
        count += 1

print("Students above average:", count)



