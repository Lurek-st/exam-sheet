# 同一组误差，该选哪种方法？ · A two-minute check

两种方法预测了同三期的需求。表里给的是绝对误差，单位为件。Both methods forecast demand for the same three periods. The table gives absolute errors in units.

| Method | Period 1 | Period 2 | Period 3 |
| --- | ---: | ---: | ---: |
| A | 0 | 0 | 6 |
| B | 3 | 3 | 3 |

**Worked question.** Recommend a method using **mean absolute error (MAE)** and justify your choice.

MAE 取绝对误差的平均数。For A, (0 + 0 + 6) / 3 = **2 units**. For B, (3 + 3 + 3) / 3 = **3 units**.

*Choose method A because its MAE is lower (2 units versus 3).*

**Try it.** Use the same three observations. Recommend a method using **mean squared error (MSE)** and justify your choice. MSE averages the squared errors. Write the first calculation and a full final sentence before opening the answer.

<details>
<summary>核对答案 · Check your answer</summary>

换了指标，每一期的误差都要先平方。For A, (0² + 0² + 6²) / 3 = **12 units²**. For B, (3² + 3² + 3²) / 3 = **9 units²**.

*Choose method B because its MSE is lower (9 units² versus 12).*

</details>
