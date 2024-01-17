# Welcome to the johncaps2 wiki!
## Python Q
* Went over loops, conditionals, functions, printing, variables, and how to import plots and numbers
'''python
def lucky7(test_number):
  ''' check if the input number is equal to 7 '''
  if (test_number > 10):
    print("your value is too high, it must be between 1 and 10")
    return 99
  elif (test_number < 1):
    print("your value is too low, it must be between 1 and 10")
    return -99
  elif (test_number == 7):
    print("lucky guess!")
    return 1
  else:
    print("incorrect - better luck next time")
    return 0
'''