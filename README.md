# Record-IMPLEMENTATION-OF-HUFFMAN-CODING

## Aim

To implement Huffman Coding to compress the data using Python.

---

## Software Required

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code

---

## Algorithm

### Step 1:
Read the input string from the user.

### Step 2:
Calculate the frequency of occurrence of each character in the input string.

### Step 3:
Create a Huffman tree by creating a node for each character and repeatedly combining the two nodes with the smallest frequencies.

### Step 4:
Traverse the Huffman tree to generate unique Huffman codes for all characters.

### Step 5:
Display the Huffman codes for each character and encode the input string using the generated Huffman codes.

---

## Program

```python
from collections import Counter
import heapq

class Node:
    def __init__(self, char, freq):
        self.char = char
        self.freq = freq
        self.left = None
        self.right = None

    def __lt__(self, other):
        return self.freq < other.freq

def generate_codes(node, code="", huffman_codes={}):
    if node is None:
        return

    if node.char is not None:
        huffman_codes[node.char] = code

    generate_codes(node.left, code + "0", huffman_codes)
    generate_codes(node.right, code + "1", huffman_codes)

def huffman_coding(text):
    frequency = Counter(text)

    heap = []
    for char, freq in frequency.items():
        heapq.heappush(heap, Node(char, freq))

    while len(heap) > 1:
        left = heapq.heappop(heap)
        right = heapq.heappop(heap)

        merged = Node(None, left.freq + right.freq)
        merged.left = left
        merged.right = right

        heapq.heappush(heap, merged)

    root = heap[0]

    huffman_codes = {}
    generate_codes(root, "", huffman_codes)

    print("\nCharacter\tHuffman Code")
    print("-----------------------------")
    for char in huffman_codes:
        print(f"{char}\t\t{huffman_codes[char]}")

    encoded = ""
    for ch in text:
        encoded += huffman_codes[ch]

    print("\nEncoded String:")
    print(encoded)

text = input("Enter the input string: ")
huffman_coding(text)
```

---

## DEVELOPED BY
## NAME : JINITH KUMAR V
## REGISTER NO : 212225040157

## Output

<img width="416" height="333" alt="image" src="https://github.com/user-attachments/assets/d7f0b2ee-32bc-41f6-856f-5d06a76850e8" />



---

## Applications

- Lossless data compression
- ZIP file compression
- JPEG image compression
- Multimedia compression
- File storage optimization
- Data transmission systems

---

## Advantages

- Reduces the size of data.
- Provides lossless compression.
- Generates optimal prefix codes.
- Improves storage and transmission efficiency.
- Widely used in compression techniques.

---

## Disadvantages

- Requires additional memory to store the Huffman tree.
- Tree construction increases processing time.
- Less effective when character frequencies are nearly equal.

---

## Result

Thus, Huffman Coding was successfully implemented using Python to compress the input data by generating optimal Huffman codes for each character.
