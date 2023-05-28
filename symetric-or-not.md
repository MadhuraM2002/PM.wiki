#include<stdio.h>

int main()

{

    int n,flag;

    printf("Enter the size of matrix\n");

    scanf("%d",&n);


    int a[100][100];

    printf("Enter the elements of the matrix\n");

    for(int i=0;i<n;i++)

    {

        for(int j=0;j<n;j++)

        {

            scanf("%d",&a[i][j]);

        }
    }

    for(int i=0;i<n;i++)

{
        for(int j=0;j<n;j++)

        {
            if(a[i][j]==a[j][i])

            {

                flag++;

            }
        }
    }

    if(flag==n*n)

    {

        printf("Matrix is symm\n");

    }
    else

        {

        printf("Matrix is non sym\n");

    }
}
