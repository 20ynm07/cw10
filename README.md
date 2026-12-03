# lab_6925833D: Compare files
#include <stdio.h>
#include <string.h>
#define BUF_LEN 256
int compare_files(FILE *file_1, FILE *file_2, char *line_1, char *line_2, int *line_number)
{
  *line_number = 0;
  while (fgets(line_1, BUF_LEN, file_1) != NULL && fgets(line_2, BUF_LEN, file_2) != NULL)
  {
    (*line_number)++;
    if (strcmp(line_1, line_2) != 0)
    {
      return 1;
    }
  }
  if (fgets(line_1, BUF_LEN, file_1) != NULL || fgets(line_2, BUF_LEN, file_2) != NULL)
  {
    (*line_number)++;
    return 1;
  }
  return 0;
}
