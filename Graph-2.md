# BFS

#include <stdio.h>
#include <stdlib.h>

#define MAX_VERTICES 100

typedef struct Node
{
    int vertex;
    struct Node* next;
} Node;

typedef struct {
    int items[MAX_VERTICES];
    int front;
    int rear;
} Queue;

void enqueue(Queue* queue, int value);
int dequeue(Queue* queue);
int isQueueEmpty(Queue* queue);

void BFS(Node* adjacency_list, int vertices, int start_vertex) {
    int visited[MAX_VERTICES] = {0};

    Queue queue;
    queue.front = 0;
    queue.rear = -1;

    enqueue(&queue, start_vertex);
    visited[start_vertex] = 1;

    printf("BFS Traversal: ");

    while (!isQueueEmpty(&queue)) {
        int current_vertex = dequeue(&queue);
        printf("%d ", current_vertex);

        Node* temp = adjacency_list[current_vertex].next;
        while (temp != NULL) {
            int adjacent_vertex = temp->vertex;
            if (!visited[adjacent_vertex]) {
                enqueue(&queue, adjacent_vertex);
                visited[adjacent_vertex] = 1;
            }
            temp = temp->next;
        }
    }
}

void enqueue(Queue* queue, int value) {
    if (queue->rear == MAX_VERTICES - 1) {
        printf("Queue is full.\n");
        return;
    }

    queue->rear++;
    queue->items[queue->rear] = value;
}

int dequeue(Queue* queue) {
    if (isQueueEmpty(queue)) {
        printf("Queue is empty.\n");
        return -1;
    }

    int item = queue->items[queue->front];
    queue->front++;

    return item;
}

int isQueueEmpty(Queue* queue) {
    return (queue->front > queue->rear);
}

Node* createNode(int vertex) {
    Node* new_node = (Node*)malloc(sizeof(Node));
    new_node->vertex = vertex;
    new_node->next = NULL;
    return new_node;
}

void addEdge(Node* adjacency_list, int src, int dest) {
    Node* new_node = createNode(dest);
    new_node->next = adjacency_list[src].next;
    adjacency_list[src].next = new_node;
}

int main() {
    int vertices = 6;
    Node adjacency_list[MAX_VERTICES];
    for (int i = 0; i < vertices; ++i)
        {
        adjacency_list[i].vertex = i;
        adjacency_list[i].next = NULL;
    }

    addEdge(adjacency_list, 0, 1);
    addEdge(adjacency_list, 0, 2);
    addEdge(adjacency_list, 2, 3);
    addEdge(adjacency_list, 3, 5);
    addEdge(adjacency_list, 5, 4);

    int start_vertex = 0;
    BFS(adjacency_list, vertices, start_vertex);

    return 0;
}
