# -Huffman-Trees-and-Codes-Greedy-Technique
# Aim:  
To implement Huffman coding using a greedy strategy to generate variable-length codes for 
characters based on their frequencies. 
# Algorithm  
1. Take each character and its frequency. 
2. Insert all characters into a min-heap (smallest frequency on top). 
3. Repeat until only one node is left in the heap: 
○ Remove the two nodes with the smallest frequency. 
○ Create a new node whose frequency is the sum of these two. 
○ Make the two nodes the left and right children of the new node. 
○ Insert the new node back into the heap. 
4. The final node left in the heap is the root of the Huffman tree. 
5. To generate codes: 
○ Move left → assign bit 0 
○ Move right → assign bit 1 
6. The sequence of 0s and 1s from root to each character becomes its Huffman code. 
# Program: 
```C
#include <stdio.h> 
#include <stdlib.h> 
typedef struct node { 
char ch; 
int freq; 
struct node *left, *right; 
} Node; 
Node* createNode(char ch, int freq) { 
Node* newNode = (Node*) malloc(sizeof(Node)); 
newNode->ch = ch; 
newNode->freq = freq; 
newNode->left = newNode->right = NULL; 
return newNode; 
} 
Node* extractMin(Node* heap[], int* size) { 
Node* min = heap[0]; 
heap[0] = heap[--(*size)]; 
int i = 0, smallest = i; 
do { 
i = smallest; 
int left = 2*i + 1, right = 2*i + 2; 
if (left < *size && heap[left]->freq < heap[smallest]->freq) 
smallest = left; 
if (right < *size && heap[right]->freq < heap[smallest]->freq) 
smallest = right; 
Node* temp = heap[i]; 
heap[i] = heap[smallest]; 
heap[smallest] = temp; 
} while (smallest != i); 
return min; 
} 
void insertHeap(Node* heap[], int* size, Node* newNode) { 
int i = (*size)++; 
heap[i] = newNode; 
while (i && newNode->freq < heap[(i - 1) / 2]->freq) { 
heap[i] = heap[(i - 1) / 2]; 
heap[(i - 1) / 2] = newNode; 
i = (i - 1) / 2; 
} 
} 
void printCodes(Node* root, int arr[], int top) { 
if (!root) return; 
if (root->left) { 
arr[top] = 0; 
printCodes(root->left, arr, top + 1); 
} 
if (root->right) { 
arr[top] = 1; 
printCodes(root->right, arr, top + 1); 
} 
if (!root->left && !root->right) { 
printf("%c: ", root->ch); 
for (int i = 0; i < top; i++) 
printf("%d", arr[i]); 
printf("\n"); 
} 
} 
int main() { 
char chars[] = {'A', 'B', 'C', 'D', 'E', 'F'}; 
int freq[]    = { 5,  9, 12, 13, 16, 45}; 
int n = 6; 
Node* heap[100]; 
int size = 0; 
for (int i = 0; i < n; i++) 
insertHeap(heap, &size, createNode(chars[i], freq[i])); 
while (size > 1) { 
Node* left = extractMin(heap, &size); 
Node* right = extractMin(heap, &size); 
Node* newNode = createNode('$', left->freq + right->freq); 
newNode->left = left; 
newNode->right = right; 
insertHeap(heap, &size, newNode); 
} 
Node* root = heap[0]; 
int code[20]; 
printf("Huffman Codes:\n"); 
printCodes(root, code, 0); 
return 0; 
}
```
# Output: 
```
Huffman Codes: 
F: 0 
C: 100 
D: 101 
A: 1100 
B: 1101 
E: 111
```
# Result: 
Thus the Program Huffman Trees and codes was executed successfully.
