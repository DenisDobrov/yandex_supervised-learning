Задача

Разработать и оценить модель машинного обучения, которая прогнозирует вероятность снижения покупательской активности клиента в ближайшие три месяца, а также использовать результаты моделирования для сегментации клиентов и выработки бизнес-рекомендаций по увеличению их активности.





Данные 

\# пути к файлам

path\_market = '/datasets/market\_file.csv'

path\_money  = '/datasets/market\_money.csv'

path\_time   = '/datasets/market\_time.csv'

path\_profit = '/datasets/money.csv'





Модели 

KNeighborsClassifier



DecisionTreeClassifier



LogisticRegression



SVC (probability=True)



Результат 

По результатам GridSearchCV лучшей моделью стала:



SVC (C=1, gamma='scale', probability=True)



с ROC-AUC: 0.921 на кросс-валидации и 0.898 на валидационной выборке



Модель хорошо обобщается, не склонна к переобучению и устойчиво предсказывает вероятность снижения покупательской активности.

