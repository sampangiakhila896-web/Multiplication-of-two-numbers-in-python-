def multiply_with_stack(num1: float, num2: float) -> float:
    """Multiplies two numbers using a stack (LIFO) data structure."""
    # 1. Initialize an empty stack using a standard Python list
    stack = []
    
    # 2. Push both numbers onto the stack
    stack.append(num1)
    stack.append(num2)
    
    # 3. Pop both numbers off the stack
    # Python's pop() safely removes and returns the last item
    factor_b = stack.pop()
    factor_a = stack.pop()
    
    # 4. Multiply the numbers and return the final product
    product = factor_a * factor_b
    return product

# --- Example Demonstration ---
if __name__ == "__main__":
    # Test cases
    number_a = 12.5
    number_b = 4.0
    
    result = multiply_with_stack(number_a, number_b)
    print(f"The product of {number_a} and {number_b} is: {result}")
    
