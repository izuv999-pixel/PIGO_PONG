import pygame
import sys

# Инициализация Pygame
pygame.init()

# Настройки окна
WIDTH, HEIGHT = 800, 600
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Пинг-Понг на Pygame")

# Ограничение FPS
clock = pygame.time.Clock()
FPS = 60

# Цвета
WHITE = (255, 255, 255)
BLACK = (0, 0, 0)

# Размеры и позиции элементов
PADDLE_WIDTH, PADDLE_HEIGHT = 15, 100
BALL_SIZE = 15

# Создание объектов через pygame.Rect (x, y, width, height)
paddle_a = pygame.Rect(50, HEIGHT // 2 - PADDLE_HEIGHT // 2, PADDLE_WIDTH, PADDLE_HEIGHT)
paddle_b = pygame.Rect(WIDTH - 50 - PADDLE_WIDTH, HEIGHT // 2 - PADDLE_HEIGHT // 2, PADDLE_WIDTH, PADDLE_HEIGHT)
ball = pygame.Rect(WIDTH // 2 - BALL_SIZE // 2, HEIGHT // 2 - BALL_SIZE // 2, BALL_SIZE, BALL_SIZE)

# Скорости (в пикселях за кадр)
PADDLE_SPEED = 7
ball_dx = 5
ball_dy = 5

# Счет игры
score_a = 0
score_b = 0
font = pygame.font.Font(None, 74)

# Главный игровой цикл
while True:
    # 1. Обработка событий (ввод пользователя и закрытие)
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            sys.exit()  # Безопасное завершение процесса

    # Управление ракетками (удерживание клавиш)
    keys = pygame.key.get_pressed()
    
    # Левая ракетка (W / S)
    if keys[pygame.K_w] and paddle_a.top > 0:
        paddle_a.y -= PADDLE_SPEED
    if keys[pygame.K_s] and paddle_a.bottom < HEIGHT:
        paddle_a.y += PADDLE_SPEED
        
    # Правая ракетка (Стрелки Вверх / Вниз)
    if keys[pygame.K_UP] and paddle_b.top > 0:
        paddle_b.y -= PADDLE_SPEED
    if keys[pygame.K_DOWN] and paddle_b.bottom < HEIGHT:
        paddle_b.y += PADDLE_SPEED

    # 2. Игровая логика и движение мяча
    ball.x += ball_dx
    ball.y += ball_dy

    # Отскок от верхнего и нижнего края
    if ball.top <= 0 or ball.bottom >= HEIGHT:
        ball_dy *= -1

    # Проверка столкновений с ракетками (функция colliderect)
    if ball.colliderect(paddle_a) and ball_dx < 0:
        ball_dx *= -1
    if ball.colliderect(paddle_b) and ball_dx > 0:
        ball_dx *= -1

    # Гол в правые ворота (Очко Игроку А)
    if ball.right >= WIDTH:
        score_a += 1
        ball.center = (WIDTH // 2, HEIGHT // 2)
        ball_dx *= -1

    # Гол в левые ворота (Очко Игроку Б)
    if ball.left <= 0:
        score_b += 1
        ball.center = (WIDTH // 2, HEIGHT // 2)
        ball_dx *= -1

    # 3. Отрисовка графики
    screen.fill(BLACK)

    # Рисуем ракетки, мяч и центральную линию
    pygame.draw.rect(screen, WHITE, paddle_a)
    pygame.draw.rect(screen, WHITE, paddle_b)
    pygame.draw.ellipse(screen, WHITE, ball)
    pygame.draw.aaline(screen, WHITE, (WIDTH // 2, 0), (WIDTH // 2, HEIGHT))

    # Отображение счета
    text_a = font.render(str(score_a), True, WHITE)
    screen.blit(text_a, (WIDTH // 4, 20))
    text_b = font.render(str(score_b), True, WHITE)
    screen.blit(text_b, (WIDTH * 3 // 4 - text_b.get_width(), 20))

    # Обновление экрана
    pygame.display.flip()
    
    # Контроль частоты кадров
    clock.tick(FPS)
