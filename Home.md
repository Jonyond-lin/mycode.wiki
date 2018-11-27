#include<stdio.h>
#include<string.h>
int main()
{
	char a[201],c;
	int i,num=0,iff=0;
	gets(a);
	for (i = 0; (c=a[i])!='\0'; ++i)
	{
		if (c=='i'&&c=='I')
		{
			iff=0;
		}else if (iff==0)
		{
			iff=1;
			num++;
		}
	}
	if (num>1)
	{
		printf("The word  \"If\" appears %d times in the text.\n", num);
	}else{
		printf("The word  \"If\" appears %d time in the text.\n", num);
	}

	return 0;
}

