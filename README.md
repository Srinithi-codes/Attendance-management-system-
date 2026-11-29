"""Attendance Management System (OOP, file handling, custom exception)."""

import os

FILE_NAME = "attendance.txt"
REQUIRED_PERCENTAGE = 75


# ---------- Custom Exception ----------
class InvalidAttendanceError(Exception):
    """Raised when attendance data is invalid."""

    def __init__(self, message):
        super().__init__(message)


# ---------- Student Class ----------
class Student:
    def __init__(self, student_id, name, total_days, present_days):
        # Encapsulation: private instance variables
        self.__student_id = student_id
        self.__name = name
        self.__total_days = 0
        self.__present_days = 0
        self.set_attendance(total_days, present_days)

    # Getters
    def get_student_id(self):
        return self.__student_id

    def get_name(self):
        return self.__name

    def get_total_days(self):
        return self.__total_days

    def get_present_days(self):
        return self.__present_days

    # Setter with validation (raises custom exception)
    def set_attendance(self, total_days, present_days):
        if total_days <= 0:
            raise InvalidAttendanceError("Total working days must be greater than 0.")
        if present_days < 0:
            raise InvalidAttendanceError("Present days cannot be negative.")
        if present_days > total_days:
            raise InvalidAttendanceError("Present days cannot exceed total working days.")
        self.__total_days = total_days
        self.__present_days = present_days

    def get_absent_days(self):
        return self.__total_days - self.__present_days

    def calculate_percentage(self):
        return round((self.__present_days / self.__total_days) * 100, 2)

    def is_eligible(self):
        return self.calculate_percentage() >= REQUIRED_PERCENTAGE

    def display_report(self):
        print("\nAttendance Report")
        print("-----------------")
        print(f"Student ID: {self.__student_id}")
        print(f"Student Name: {self.__name}")
        print(f"Total Working Days: {self.__total_days}")
        print(f"Present Days: {self.__present_days}")
        print(f"Absent Days: {self.get_absent_days()}")
        print(f"\nAttendance Percentage: {self.calculate_percentage():g}%")
        print(f"Status: {'Eligible' if self.is_eligible() else 'Not Eligible'}")

    def to_line(self):
        return f"{self.__student_id},{self.__name},{self.__total_days},{self.__present_days}\n"

    @staticmethod
    def from_line(line):
        sid, name, total, present = line.strip().split(",")
        return Student(sid, name, int(total), int(present))


# ---------- File Handling ----------
class AttendanceManager:
    def __init__(self, file_name=FILE_NAME):
        self.file_name = file_name

    def load_students(self):
        students = {}
        if not os.path.exists(self.file_name):
            return students
        try:
            with open(self.file_name, "r") as f:
                for line in f:
                    if line.strip():
                        s = Student.from_line(line)
                        students[s.get_student_id()] = s
        except (ValueError, InvalidAttendanceError):
            print("Warning: some records in the file were corrupted.")
        except IOError as e:
            print("Error reading file:", e)
        return students

    def save_student(self, student):
        """Add a new record, or update it if the ID already exists."""
        students = self.load_students()
        students[student.get_student_id()] = student
        try:
            with open(self.file_name, "w") as f:
                for s in students.values():
                    f.write(s.to_line())
            print("\nAttendance saved successfully.")
        except IOError as e:
            print("Error writing file:", e)

    def display_all(self):
        students = self.load_students()
        if not students:
            print("\nNo attendance records found.")
            return
        print("\nID     Name         Total  Present  Absent  Percentage  Status")
        print("-" * 64)
        for s in students.values():
            status = "Eligible" if s.is_eligible() else "Not Eligible"
            print(f"{s.get_student_id():<6} {s.get_name():<12} {s.get_total_days():<6} "
                  f"{s.get_present_days():<8} {s.get_absent_days():<7} "
                  f"{s.calculate_percentage():g}%".ljust(56) + f" {status}")

    def display_low_attendance(self):
        students = self.load_students()
        low = [s for s in students.values() if not s.is_eligible()]
        if not low:
            print(f"\nNo students below {REQUIRED_PERCENTAGE}% attendance.")
            return
        print(f"\nStudents with attendance below {REQUIRED_PERCENTAGE}%:")
        print("-" * 40)
        for s in low:
            print(f"{s.get_student_id()} - {s.get_name()} ({s.calculate_percentage():g}%)")


# ---------- Main Program ----------
def mark_attendance(manager):
    try:
        sid = input("Enter Student ID: ").strip()
        name = input("Enter Student Name: ").strip()
        if not sid or not name:
            raise InvalidAttendanceError("Student ID and name cannot be empty.")
        total = int(input("Enter Total Working Days: "))
        present = int(input("Enter Present Days: "))

        student = Student(sid, name, total, present)
        student.display_report()
        manager.save_student(student)
    except ValueError:
        print("Invalid input: please enter numbers for days.")
    except InvalidAttendanceError as e:
        print("Error:", e)


def main():
    manager = AttendanceManager()
    while True:
        print("\n===== Attendance Management System =====")
        print("1. Mark Attendance")
        print("2. Display All Records")
        print(f"3. Show Students Below {REQUIRED_PERCENTAGE}%")
        print("4. Exit")
        choice = input("Enter your choice: ").strip()

        if choice == "1":
            mark_attendance(manager)
        elif choice == "2":
            manager.display_all()
        elif choice == "3":
            manager.display_low_attendance()
        elif choice == "4":
            print("Goodbye!")
            break
        else:
            print("Invalid choice. Try again.")


if __name__ == "__main__":
    main()
