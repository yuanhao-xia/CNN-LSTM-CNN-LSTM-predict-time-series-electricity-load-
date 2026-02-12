CNN-LSTM对时间序列（电力负荷）进行预测

项目代码使用通义千问的Q3-max-think生成，整体效果较为不错，对于我这种代码小白也能看懂并且上手修改。

<img width="1027" height="199" alt="image" src="https://github.com/user-attachments/assets/5e260372-d3ff-4b95-a740-2e2cc2a5e20d" />

在终端窗口会出现四个运行警告，可以放心忽略，这是TensorFlow的特性决定的，不会影响代码运行。

整个数据集采用生成的方式，便于后续替换并且能够一份代码跑通整个预测，数据集的生成原理也比较合理，可以作为训练模型的数据，和真实的电力负荷情况是类似的。
虽然没有引入骤升骤降的特殊序列，但正常训练也不需要（带骤升骤降的也不好用CNN-LSTM预测出来）。

<img width="4165" height="2968" alt="load_patterns" src="https://github.com/user-attachments/assets/bfc0ff8f-e4b9-4ba6-a001-9bf4decfc23d" />

最后的预测输出是用的测试集作为输入，所以可以用测试集比对预测效果，预测的数据对齐情况还是很可以的。

<img width="4169" height="1769" alt="prediction_comparison" src="https://github.com/user-attachments/assets/f60b49f2-3df7-403f-9187-9d369c33f727" />


