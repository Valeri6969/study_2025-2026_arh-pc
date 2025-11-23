# РОССИЙСКИЙ УНИВЕРСИТЕТ ДРУЖБЫ НАРОДОВ

**Факультет физико-математических и естественных наук**

**Кафедра прикладной информатики и теории вероятностей**

## ОТЧЕТ
### по лабораторной работе № 6

**Дисциплина:** Архитектура компьютера

**Студент:** Свиридов Валерий Геннадьевич  
**Группа:** НПИбд-02-25

**МОСКВА**  
2025 г.

---

## Цель работы
Освоение арифметических инструкций языка ассемблера NASM.

## Ход работы

### 1. Символьные и численные данные в NASM

###1. Создал каталог для программы лабораторной работы № 6 и создал файл lab6-1.asm:

```bash
mkdir ~/work/arch-pc/lab06
cd ~/work/arch-pc/lab06
touch lab6-1.asm



### 2. Ввел в файл lab6-1.asm текст программы из листинга 6.1:
#include 'in_out.asm'

SECTION .bss
buf1: RESB 80

SECTION .text
GLOBAL _start
_start:
    mov eax,'6'
    mov ebx,'4'
    add eax,ebx
    mov [buf1],eax
    mov eax,buf1
    call sprintLF
    call quit



### 3. Создал исполняемый файл и запустил его:
nasm -f elf lab6-1.asm
ld -m elf_i386 -o lab6-1 lab6-1.o
./lab6-1
Результат: символ 'j' (код 106 = 54+52)



4. Изменил программу, заменив символы на числа:
mov eax,6
mov ebx,4
Результат: символ с кодом 10 (LF - перевод строки) не отображается видимым образом.



5. Создал файл lab6-2.asm:
touch ~/work/arch-pc/lab06/lab6-2.asm
Текст программы:
#include 'in_out.asm'
SECTION .text
GLOBAL _start
_start:
    mov eax,'6'
    mov ebx,'4'
    add eax,ebx
    call iprintLF
    call quit
Результат: число 106
После замены на числа:
mov eax,6
mov ebx,4
Результат: число 10



6. Создал файл lab6-3.asm для вычисления выражения 𝑓(𝑥) = (5 ∗ 2 + 3)/3:
#include 'in_out.asm'

SECTION .data
div: DB 'Результат: ',0
rem: DB 'Остаток от деления: ',0

SECTION .text
GLOBAL _start
_start:
    mov eax,5
    mov ebx,2
    mul ebx
    add eax,3
    xor edx,edx
    mov ebx,3
    div ebx
    mov edi,eax
    mov eax,div
    call sprint
    mov eax,edi
    call iprintLF
    mov eax,rem
    call sprint
    mov eax,edx
    call iprintLF
    call quit
Результат работы программы:
Результат: 4
Остаток от деления: 1




7. Создал файл variant.asm для вычисления варианта по номеру студенческого билета:
#include 'in_out.asm'

SECTION .data
msg: DB 'Введите № студенческого билета: ',0
rem: DB 'Ваш вариант: ',0

SECTION .bss
x: RESB 80

SECTION .text
GLOBAL _start
_start:
    mov eax, msg
    call sprintLF
    mov ecx, x
    mov edx, 80
    call sread
    mov eax,x
    call atoi
    xor edx,edx
    mov ebx,20
    div ebx
    inc edx
    mov eax,rem
    call sprint
    mov eax,edx
    call iprintLF
    call quit
Ответы на вопросы:



1) Строки для вывода "Ваш вариант:":
mov eax, rem
call sprint



2) Назначение инструкций ввода:
mov ecx, x      ; загружает адрес буфера x в ecx
mov edx, 80     ; устанавливает максимальную длину ввода
call sread      ; вызывает функцию чтения строки


3) Назначение "call atoi" - преобразование ASCII-строки в число


4) Строки вычисления варианта:
xor edx, edx    ; обнуление edx
mov ebx, 20     ; установка делителя
div ebx         ; деление на 20
inc edx         ; увеличение остатка на 1


5) Регистр для остатка - EDX


6) Назначение "inc edx" - увеличение остатка для нумерации вариантов от 1 до 20


7) Строки вывода результата:
mov eax, rem
call sprint
mov eax, edx
call iprintLF

Задание для самостоятельной работы
Написана программа вычисления выражения 𝑦 = 𝑓(𝑥) для варианта 9:
𝑓(𝑥) = 10 + (31𝑥 − 5)
Программа выводит выражение для вычисления, запрашивает ввод значения 𝑥, вычисляет заданное выражение и выводит результат вычислений.

Тестовые значения:

    𝑥₁ = 3: 𝑓(3) = 98

    𝑥₂ = 1: 𝑓(1) = 36

Вывод

В ходе лабораторной работы были освоены арифметические инструкции языка ассемблера NASM, изучены особенности работы с символьными и численными данными, а также реализованы программы для вычисления арифметических выражений.

