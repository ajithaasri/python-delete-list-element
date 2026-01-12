# python-delete-list-element

# Python program to delete an element from a list by index

numbers = [3, 4, 1, 9, 6, 2, 8]
print("Original list:", numbers)

# Input index to delete
x = int(input("Enter the position (index) of the element to be deleted: "))

# Check if index is valid
if 0 <= x < len(numbers):
    numbers.pop(x)
    print("Updated list:", numbers)
else:
    print("Invalid index! Please enter a number between 0 and", len(numbers)-1)

OUTPUT:

Original list: [3, 4, 1, 9, 6, 2, 8]
Enter the position (index) of the element to be deleted: 3
Updated list: [3, 4, 1, 6, 2, 8]
