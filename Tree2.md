# All traverse with delete operation:


#include <stdio.h>

#include <stdlib.h>

#include <time.h>

// Structure for a binary tree node

struct node 
{

    int data;

    struct node* l;

    struct node* r;

};


// Function to create a new node

struct node* createnode(int data)

 {

    struct node* newnode = (struct node*)malloc(sizeof(struct node));

    if (newnode == NULL)

 {

        printf("Memory allocation failed!");

        exit(1);

    }

    newnode->data = data;

    newnode->l = newnode->r= NULL;

    return newnode;

}


// Function to insert a node in a binary tree

struct node* insertnode(struct node* root, int data) 

{

    if (root == NULL)

    {

        root = createnode(data);

    }

    else

    {

        if (data <= root->data)

        {

            root->l = insertnode(root->l, data);

        }

        else

        {

            root->r = insertnode(root->r, data);

        }

    }

    return root;

}


// Function to traverse the binary tree in pre-order

void traversepreorder(struct node* root, FILE* fp1)

{

    if (root != NULL)

    {

        fprintf(fp1, "%d ", root->data);

        traversepreorder(root->l, fp1);

        traversepreorder(root->r, fp1);

    }

}


// Function to traverse the binary tree in post-order

void traversepostorder(struct node* root, FILE* fp1)

{

    if (root != NULL)

    {

        traversepostorder(root->l, fp1);

        traversepostorder(root->r, fp1);

        fprintf(fp1, "%d ", root->data);

    }

}


// Function to traverse the binary tree in-order

void traverseinorder(struct node* root, FILE* fp1)

 {

    if (root != NULL)

    {

        traverseinorder(root->l, fp1);

        fprintf(fp1, "%d ", root->data);

        traverseinorder(root->r, fp1);

    }

}

void traversedecendingorder(struct node* root, FILE* fp1)

 {

    if (root != NULL)

    {

       traversedecendingorder(root->r, fp1);

        fprintf(fp1, "%d ", root->data);

        traversedecendingorder(root->l, fp1);

    }

}

struct node* findminnode(struct node* node)

 {

    struct node* current = node;

    while (current && current->l != NULL) 
{

        current = current->l;

    }

    return current;

}


// Function to delete a node from a binary search tree

struct node* deletenode(struct node* root, int data)

{

    if (root == NULL) 
{

        return root;

    }

    else if (data < root->data)

        {

        root->l = deletenode(root->l, data);

    }

    else if (data > root->data)

        {

        root->r = deletenode(root->r, data);

    }

    else

        {

        // Case 1: No child or one child

        if (root->l == NULL)
 {

            struct node* temp = root->r;

            free(root);

            return temp;

        } 
else if (root->r== NULL)
 {
            struct node* temp = root->l;

            free(root);

            return temp;

        }

        // Case 2: Two children

        struct node* temp = findminnode(root->r);

        root->data = temp->data;

        root->r= deletenode(root->r, temp->data);

    }

    return root;

}

int main()
 {
    struct node* root = NULL;

    FILE* fp_number;

    FILE* fp_inorder;

    FILE* fp_preorder;

    FILE* fp_postorder;

    FILE* fp_decendingorder;

    FILE* fp_delete;

    fp_number = fopen("number.txt", "w");

    fp_inorder = fopen("inorder.txt", "w");

    fp_preorder = fopen("preorder.txt", "w");

    fp_postorder = fopen("postorder.txt", "w");

    fp_decendingorder=fopen("decending.txt","w");

    fp_delete=fopen("delete.txt","w");

    int choice, n,value;


    while (1)
 {
        printf("1. Insert Node\n");

        printf("2. Traverse In_Order\n");

        printf("3. Traverse Pre_Order\n");

        printf("4. Traverse Post_Order\n");

        printf("5. Traverse decending_Order\n");

        printf("6. to delete\n");

        printf("7. Exit\n");

        printf("Enter your choice: ");

        scanf("%d", &choice);


        switch (choice)

        {

            case 1:

                printf("Enter 10 numbers\n");

                for(int i=0;i<10;i++)

                {

                    scanf("%d",&n);

                }

                root = insertnode(root, n);

                fprintf(fp_number, "%d\n", n);

                printf("Node (%d) inserted successfully.\n", n);

                break;

            case 2:

                printf("\n In-Order traversal: ");

                traverseinorder(root, fp_inorder);

                printf("\n");

                break;

            case 3:

                printf("\n Pre-Order traversal: ");

                traversepreorder(root, fp_preorder);

                printf("\n");

                break;

            case 4:

                printf("\n Post-Order traversal: ");

                traversepostorder(root, fp_postorder);

                printf("\n");

                break;

                 case 5:

                printf("\n decending-Order traversal: ");

                traversedecendingorder(root, fp_decendingorder);

                printf("\n");

                break;

                case 6: printf("Enter the value to be deleted: ");

                scanf("%d", &value);

                root = deletenode(root, value);

                printf("Node deleted successfully.\n");

                break;

            case 7:

                printf("Exiting program.\n");

                fclose(fp_number);

                fclose(fp_inorder);

                fclose(fp_preorder);

                fclose(fp_postorder);

                fclose(fp_decendingorder);

                exit(0);

            default:

                printf("Invalid choice. Please try again.\n");

        }

    }


    return 0;

}
