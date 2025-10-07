NAME = libft.a
CC = cc
CFLAGS = -Wall -Wextra -Werror

# All .c sources: libft + printf
SRC = \
	ft_memset.c ft_bzero.c ft_memcpy.c ft_memmove.c ft_memchr.c ft_memcmp.c ft_strlen.c \
	ft_isalpha.c ft_isdigit.c ft_isalnum.c ft_isascii.c ft_isprint.c ft_toupper.c ft_tolower.c \
	ft_strchr.c ft_strrchr.c ft_strncmp.c ft_strlcpy.c ft_strlcat.c ft_strnstr.c \
	ft_atoi.c ft_calloc.c ft_strdup.c ft_substr.c ft_strjoin.c ft_strtrim.c ft_split.c \
	ft_itoa.c ft_strmapi.c ft_putchar_fd.c ft_putstr_fd.c ft_putendl_fd.c ft_putnbr_fd.c \
	ft_striteri.c \
	ft_printf.c ft_parse_fmt.c ft_print_fmt_char.c ft_print_fmt_hex.c ft_print_fmt_number.c \
	ft_print_fmt_ptr.c ft_print_fmt_string.c ft_print_fmt_unsigned.c ft_print_format.c \
	ft_helper.c ft_helper_2.c ft_to_hexbase.c ft_to_hexptr.c ft_unsigned_itoa.c

OBJ = $(SRC:.c=.o)

# -----------------------------
# Targets
# -----------------------------
all: $(NAME)

$(NAME): $(OBJ)
	ar rcs $(NAME) $(OBJ)

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	rm -f $(OBJ)

fclean: clean
	rm -f $(NAME)

re: fclean all

.PHONY: all clean fclean re
