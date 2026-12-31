# Day2 GPIO 点灯
1. 工程：STM32CubeMX + Keil MDK，STM32F1 系列
2. 引脚配置：PA0，配置为 GPIO_Output（输出推挽）
3. 接线：
   - PA0 → LED 阳极（串 220Ω 限流电阻）
   - LED 阴极 → GND
4. 程序逻辑：
   在 while(1) 循环内调用 HAL_GPIO_TogglePin 翻转 PA0，HAL_Delay(500) 延时 500ms
5. 预期现象：LED 以 0.5 秒间隔闪烁
6. 编译结果：0 Error，0 Warning
main.c 里核心代码片段
while (1)
{
  /* USER CODE END WHILE */
  HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_0);
  HAL_Delay(500);
  /* USER CODE BEGIN 3 */
}
<img width="2880" height="1800" alt="屏幕截图 2026-12-31 215023" src="https://github.com/user-attachments/assets/6383092c-6317-463d-9594-8bde369454de" />
