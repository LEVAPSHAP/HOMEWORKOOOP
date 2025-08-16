# Задание 1: Наследование
    class Mentor:
    def __init__(self, name, surname):
        self.name = name
        self.surname = surname
        self.courses_attached = []

    class Lecturer(Mentor):
    def __init__(self, name, surname):
        super().__init__(name, surname)
        self.grades = {}

    class Reviewer(Mentor):
    def __init__(self, name, surname):
        super().__init__(name, surname)

    def rate_hw(self, student, course, grade):
        if not (1 <= grade <= 10):
            return 'Ошибка: оценка должна быть от 1 до 10'
        if isinstance(student, Student) and course in self.courses_attached and course in student.courses_in_progress:
            if course in student.grades:
                student.grades[course].append(grade)
            else:
                student.grades[course] = [grade]
        else:
            return 'Ошибка: неверные параметры'

# Задание 2: Атрибуты и взаимодействие классов.
    class Student:
    def __init__(self, name, surname, gender):
        self.name = name
        self.surname = surname
        self.gender = gender
        self.finished_courses = []
        self.courses_in_progress = []
        self.grades = {}

    def rate_lecture(self, lecturer, course, grade):
        if not (1 <= grade <= 10):
            return 'Ошибка: оценка должна быть от 1 до 10'
        if isinstance(lecturer, Lecturer) and course in lecturer.courses_attached:
            if course in self.courses_in_progress:
                lecturer.grades.setdefault(course, []).append(grade)
            else:
                return 'Ошибка: студент не записан на курс'
        else:
            return 'Ошибка: неверный тип лектора или курс'

    # Задание 3: Полиморфизм и магические методы
    def __str__(self):
        avg_grade = self.get_average_grade()
        return (f"Имя: {self.name}\n"
                f"Фамилия: {self.surname}\n"
                f"Средняя оценка за домашние задания: {avg_grade:.1f}\n"
                f"Курсы в процессе изучения: {', '.join(self.courses_in_progress)}\n"
                f"Завершенные курсы: {', '.join(self.finished_courses)}")

    def get_average_grade(self):
        if not self.grades:
            return 0
        total_grades = [grade for grades in self.grades.values() for grade in grades]
        return sum(total_grades) / len(total_grades)

    def __lt__(self, other):
        return self.get_average_grade() < other.get_average_grade()

    def __eq__(self, other):
        return self.get_average_grade() == other.get_average_grade()

    class Lecturer:
    def __str__(self):
        avg_grade = self.get_average_grade()
        return (f"Имя: {self.name}\n"
                f"Фамилия: {self.surname}\n"
                f"Средняя оценка за лекции: {avg_grade:.1f}")

    def get_average_grade(self):
        if not self.grades:
            return 0
        total_grades = [grade for grades in self.grades.values() for grade in grades]
        return sum(total_grades) / len(total_grades)

    def __lt__(self, other):
        return self.get_average_grade() < other.get_average_grade()

    def __eq__(self, other):
        return self.get_average_grade() == other.get_average_grade()

    class Reviewer:
    def __str__(self):
        return (f"Имя: {self.name}\n"
                f"Фамилия: {self.surname}")

# Задание 4: Полевые испытания
    def get_average_student_grade(students, course):
       total_grades = []
    for student in students:
        if course in student.grades:
            total_grades.extend(student.grades[course])
    if not total_grades:
        return 0
    return sum(total_grades) / len(total_grades)

    def get_average_lecturer_grade(lecturers, course):
       total_grades = []
    for lecturer in lecturers:
        if course in lecturer.grades:
            total_grades.extend(lecturer.grades[course])
    if not total_grades:
        return 0
    return sum(total_grades) / len(total_grades)

# Создание экземпляров классов для тестирования
# Студенты
    student1 = Student('Алёхина', 'Ольга', 'Ж')
    student2 = Student('Петров', 'Иван', 'М')

# Лекторы
    lecturer1 = Lecturer('Иван', 'Иванов')
    lecturer2 = Lecturer('Анна', 'Сидорова')

# Эксперты
    reviewer1 = Reviewer('Пётр', 'Петров')
    reviewer2 = Reviewer('Мария', 'Иванова')

# Настройка курсов
    student1.courses_in_progress += ['Python', 'Java']
    student2.courses_in_progress += ['Python', 'C++']

    lecturer1.courses_attached += ['Python', 'C++']
    lecturer2.courses_attached += ['Python', 'Java']

    reviewer1.courses_attached += ['Python', 'C++']
    reviewer2.courses_attached += ['Java']

# Тестирование выставления оценок
    reviewer1.rate_hw(student1, 'Python', 9)
    reviewer1.rate_hw(student1, 'Python', 8)
    reviewer2.rate_hw(student2, 'Java', 10)

# Тестирование оценок лекторам
    student1.rate_lecture(lecturer1, 'Python', 8)
    student2.rate_lecture(lecturer1, 'Python', 9)
    student1.rate_lecture(lecturer2, 'Java', 7)

# Вывод информации
    print("Тестирование студентов:")
    print(student1)
    print(student2)

    print("\nТестирование лекторов:")
    print(lecturer1)
    print(lecturer2)

    print("\nТестирование экспертов:")
    print(reviewer1)
    print(reviewer2)

# Проверка функций подсчета средних оценок
    print("\nСредняя оценка студентов по Python:",
      get_average_student_grade([student1, student2], 'Python'))

    print("Средняя оценка лекторов по Python:",
      get_average_lecturer_grade([lecturer1, lecturer2], 'Python'))

# Проверка сравнения
    print("\nСравнение студентов по оценкам:")
    print(student1 > student2)  # Пример сравнения

    print("Сравнение лекторов по оценкам:")
    print(lecturer1 > lecturer2)  # Пример сравнения
