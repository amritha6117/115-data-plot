# 115-data-plot
pip install matplotlib
pip install seaborn
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
np.random.seed(0)
x= np.arange(0, 10, 0.1)
y=np.sin(x) + np.random.normal(0, 0.1, len(x))
data box = np.random.normal(0, 1, 100)
data_hist = np.random.randn(1000)
plt.figure(figsize=(15, 5))
plt.subplot(1, 3.1)
plt.plot(x, y, 'b', label='Sin with Noise')
plt.title("Line Plot")
plt.xlabel("Time")
plt.ylabel("Amplitude")
plt.grid(True)
12115
plt.subplot(1.3.2)
sns.boxplot(data=data box, color='green')
plt.title("Box Plot")
plt.subplot(1, 3, 3)
plt.hist(data_hist, bins=30, color=purple', edgecolor=black, alpha=0.7)
plt.title("Histoaram")
plt.xlabel("Value")
plt.ylabel(“Frequency")
plt.tiaht lavout()
olt.show()
Output.
Line Plot
mplitu
Box Plot
