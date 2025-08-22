// Online C compiler to run C program online
#include <stdio.h>
void reverse();
int main(){
    printf("enter a number: ");
    reverse();
    return 0;
}
void reverse(){
    char c;
    scanf("%c",&c);
    if(c!='\n'){
        reverse();
        printf("%c",c);
        
    }
}
