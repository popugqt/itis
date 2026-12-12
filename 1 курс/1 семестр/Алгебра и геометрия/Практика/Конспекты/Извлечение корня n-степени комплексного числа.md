# <span style="color:#D58EAD">Извлечение корня n-степени комплексного числа</span>

---

У нас есть комплексное число - корень из n-степени комплексного числа
$$
w=\rho(\cos\theta+i\sin\theta)
$$
И другое комплексное число
$$
z=r(\cos \phi +i\sin \phi)
$$
Скажем, что
$$
w^n=z
$$
Комплексные числа равны тогда, когда равны их модули, а также не мнимые и мнимые части
$$
w^n=\rho^n(\cos n\theta+i\sin n\theta)
$$
$$
z=r(\cos \phi+i\sin \phi)
$$
$$
\rho^n=r
$$
$$
\rho=\sqrt[n]{ r }
$$
Так как ${}\sin\alpha{}$ и ${}\cos \alpha{}$ периодические функции, имеющие период ${}2\pi{}$, то, чтобы числа были равны, мы должны добавить ${}2\pi k, k \in \mathbb{N}{}$ и приравнять аргументы
$$
n\theta=\phi+2\pi k
$$
Выражаем ${}\theta{}$
$$
\theta=\frac{\phi+2\pi k}{n}
$$
Записываем итоговую формулу
$$
\boxed{
\sqrt[n]{ z }=\sqrt[n]{ r }\big(\cos \frac{\phi+2\pi k}{n}-i\sin\frac{\phi+2\pi k}{n}\big)
}
$$
