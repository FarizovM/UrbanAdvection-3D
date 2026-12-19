# Математичний апарат UrbanAdvection 3D

## Призначення документа

Цей документ описує математичні моделі, чисельні схеми, геометричні алгоритми та візуальні перетворення, які фактично використовує поточна реалізація UrbanAdvection-3D. Опис прив'язаний до коду, тому відокремлює фізичні рівняння від напівемпіричних поправок, евристик і процедур візуалізації.

Головний висновок: система містить reduced-order модель переносу пасивного скаляра на voxel-сітці, wind-aware IDW-інтерполяцію, зворотне particle tracing з random walk та набір геометричних процедур PostGIS/NumPy. Формальних теорем, доведень, розв'язувача Нав'є-Стокса або незалежної фізичної валідації в репозиторії немає.

## Карта функцій і математичних моделей

| Функція або endpoint | Призначення | Основний математичний апарат |
|---|---|---|
| [`calculate_dispersion`](../apps/simulation-worker/services/dispersion.py#L682) | `/api/plume`, `/api/temperature-plume`, асинхронний `/api/dispersion` для `pollution` і `heat` | 3D рівняння адвекції-дифузії, явна схема Ейлера, upwind-адвекція, скінченнорізницевий лапласіан, маски будівель і джерело |
| [`calculate_city_idw`](../apps/simulation-worker/services/city_idw.py#L6) | Режим `city-idw` | Вітро-зважена inverse-distance weighting інтерполяція |
| [`calculate_reverse_trajectory`](../apps/simulation-worker/services/trajectory.py#L8) | `/api/reverse-trajectory` | Зворотна адвекція, дискретний random walk, евристичне обходження будівель |
| [`get_nearest_posts`](../apps/simulation-worker/controllers/getNearestPost.py#L4) | `/api/nearest-post` | Геодезична відстань і просторовий фільтр PostGIS `geography` |
| [`_build_wind_streamlines`](../apps/simulation-worker/services/dispersion.py#L537) | Візуальні лінії вітру на карті | Параметричні прямі, нормаль до напрямку, пошук вільної сусідньої клітинки |
| [`_point_in_ring`](../apps/simulation-worker/services/dispersion.py#L338) | Перевірка покриття клітинки полігоном | Ray casting, правило парності перетинів |
| `_rasterize_buildings`, `_rasterize_canyons` | Перенесення полігонів на grid | Центри клітинок, point-in-polygon, максимум висоти |
| `plumeColor`, `heatColor`, `buildingRiskColor` | Кольорове кодування у frontend | Нормалізація, лінійна інтерполяція, piecewise linear color scale |

### Допоміжні функції ядра

| Функція | Математична операція |
|---|---|
| `_project_point` | Перетворення WGS84 у метричну CRS через PostGIS `ST_Transform` |
| `_load_terrain` | Bilinear resampling DEM, median fill для NaN |
| `_load_buildings` | Метрика площі footprint через `ST_Area`, обмеження висоти до `0-500 m` |
| `_load_canyons` | Буферизація геометрії на $W/2$ та вибір об'єктів через `ST_Intersects` |
| `_load_building_height_grid` | Растеризація висот і pixelwise maximum через `ST_Union(..., 'MAX')` |
| `_iter_polygons` | Розгортання `Polygon` і `MultiPolygon` у послідовність кілець |
| `_rasterize_buildings_with_id` | Та сама point-in-polygon схема, але з integer ID клітинки для building exposure |
| `_horizontal_neighbor` | Зсув stencil із нульовими зовнішніми значеннями для адвекції |
| `_neumann_neighbor` | Зсув stencil з копіюванням крайового значення для нульового нормального градієнта |

## Позначення та одиниці

| Позначення | Значення | Типова одиниця |
|---|---|---|
| $C(x,y,z,t)$ | Пасивний скаляр: концентрація або умовне температурне поле | `g/m3` для pollution, `K (passive scalar)` для heat |
| (u,v) | Горизонтальні компоненти швидкості вітру по осях (x,y) | `m/s` |
| $K_h,K_v$ | Горизонтальна та вертикальна ефективна дифузивність | `m2/s` |
| (S) | Об'ємна інтенсивність джерела в PDE | `C/s`, для викиду (Q/V) це `g/(m3 s)` |
| (Q) | Потужність точкового джерела `emission_rate_gps` | `g/s` у режимі pollution |
| (Delta x) | Горизонтальна роздільна здатність grid | `m` |
| (Delta z) | Вертикальна роздільна здатність grid | `m` |
| (R) | Радіус кругової області розрахунку | `m` |
| (T) | Тривалість сценарію | `s` |
| (z_0) | Параметр шорсткості поверхні `roughness_m` | `m` |
| $z_{ref}$ | Висота, на якій задана швидкість вітру | `m` |

## Просторова система координат

### Географічні та метричні координати

Вхідні точки задаються як longitude/latitude у WGS84 (`EPSG:4326`). Для чисельних операцій PostGIS переводить їх у метричну систему `EPSG:32636` через `ST_Transform` у [`_project_point`](../apps/simulation-worker/services/dispersion.py#L24). Площі будівель та відстані для розрахункової grid також обчислюються в метричній системі.

### Локальне наближення longitude/latitude

Для зворотного перетворення невеликої локальної області використовується тангенціальна апроксимація у [`_local_to_lon_lat`](../apps/simulation-worker/services/dispersion.py#L523):

$$
\mathrm{lat} = \mathrm{lat}_0 + \frac{y-y_0}{111320},
$$

$$
\mathrm{lng} = \mathrm{lng}_0 + \frac{x-x_0}{111320\cos(\mathrm{lat}_0\pi/180)}.
$$

Те саме наближення використовується в `calculate_city_idw`. Воно прийнятне для локальної області кількох кілометрів, але не є повною геодезичною проєкцією для довгих відстаней.

### Центри клітинок і розмір grid

Горизонтальні центри клітинок:

$$
x_i = x_{min} + \left(i+\frac12\right)\Delta x,
\qquad
y_j = y_{min} + \left(j+\frac12\right)\Delta x.
$$

Вертикальні центри voxel:

$$
z_k = \left(k+\frac12\right)\Delta z.
$$

Кількість клітинок:

$$
n_x=n_y=\left\lceil\frac{2R}{\Delta x}\right\rceil,
\qquad
n_z=\left\lceil\frac{z_{max}}{\Delta z}\right\rceil.
$$

Розрахункова область обмежується круговою маскою:

$$
M_{ij}=1\quad\text{якщо}\quad (x_i-x_c)^2+(y_j-y_c)^2\le R^2,
$$

інакше ($M_{ij}=0$). Код встановлює $C=0$ за межами цієї маски після кожного часового кроку ([`calculate_dispersion`: рядки 780-783 і 899-902](../apps/simulation-worker/services/dispersion.py#L780)).

## Геометрична підготовка даних

### Точкова перевірка полігона

`_point_in_ring` ([рядок 338](../apps/simulation-worker/services/dispersion.py#L338)) реалізує векторизований ray-casting. Для кожного ребра полігона (P_0=(x_0,y_0)), (P_1=(x_1,y_1)) обчислюється:

$$
\mathrm{crosses}= (y_0>y)\ne(y_1>y),
$$

$$
x_{cross}=x_0+(x_1-x_0)\frac{y-y_0}{y_1-y_0+\varepsilon}.
$$

Точка вважається всередині, якщо кількість перетинів променя з ребрами непарна. Реалізація накопичує результат операцією XOR:

$$
\mathrm{inside}\leftarrow\mathrm{inside}\oplus
\left(\mathrm{crosses}\land(x<x_{cross})\right).
$$

Додатково з внутрішнього результату виключаються кільця-отвори полігона.

Це алгоритмічне правило парності, а не окрема фізична теорема. У репозиторії воно перевіряється тестом [`test_point_in_ring_classifies_grid_points`](../apps/simulation-worker/tests/test_dispersion_geometry.py#L6).

### Растеризація висот будівель

Для кожного центру горизонтальної клітинки формується максимальна висота будівлі:

$$
H_{ij}=\max\left(\{h_b\mid(x_i,y_j)\in\mathrm{footprint}_b\}\cup\{0\}\right).
$$

Отвори полігона виключаються. Реалізація [`_rasterize_buildings`](../apps/simulation-worker/services/dispersion.py#L368) використовує цю формулу через point-in-polygon і `np.maximum`. Альтернативний PostGIS-шлях [`_load_building_height_grid`](../apps/simulation-worker/services/dispersion.py#L216) растеризує кожну будівлю і об'єднує растри операцією `ST_Union(..., 'MAX')`.

Для 3D voxel-маски вводиться:

$$
B_{kji}=\mathbf{1}\{z_k\le H_{ji}\},
$$

де (B=1) означає заблоковану клітинку. Заблоковані клітинки примусово мають (C=0).

### Висоти та пропуски DEM

DEM resample-иться PostGIS через bilinear resampling. Якщо значення висоти відсутнє, код замінює його медіаною скінченних значень:

$$
h_{fill}=\operatorname{median}\{h_{ij}:h_{ij}\text{ скінченне}\}.
$$

Це заповнення використовується в [`_load_terrain`](../apps/simulation-worker/services/dispersion.py#L38), а не є фізичною моделлю рельєфу.

## Основна модель дисперсії

### Неперервне рівняння

Базове рівняння, яке описує логіку розрахунку:

$$
\frac{\partial C}{\partial t}
+u\frac{\partial C}{\partial x}
+v\frac{\partial C}{\partial y}
=K_h\left(\frac{\partial^2C}{\partial x^2}+\frac{\partial^2C}{\partial y^2}\right)
+K_v\frac{\partial^2C}{\partial z^2}+S.
$$

Це анізотропна форма рівняння адвекції-дифузії для пасивного скаляра. У загальному записі вона відповідає:

$$
\frac{\partial C}{\partial t}+\mathbf{u}\cdot\nabla C
=\nabla\cdot(K\nabla C)+S,
$$

де в реалізації $K=\operatorname{diag}(K_h,K_h,K_v)$. Модель не розв'язує окреме поле тиску, рівняння Нав'є-Стокса, buoyancy, хімічні реакції або осадження.

Головна реалізація: [`calculate_dispersion`](../apps/simulation-worker/services/dispersion.py#L682), часовий цикл - рядки 876-906.

### Напрямок і компоненти вітру

Вхідний `wind_from_deg` означає напрямок, звідки дме вітер. Напрямок руху:

$$
\theta_{to}=\operatorname{mod}(\mathrm{wind\_from\_deg}+180^\circ,360^\circ).
$$

За швидкістю (U) компоненти задаються як:

$$
u_0=U\sin\theta_{to},
\qquad
v_0=U\cos\theta_{to}.
$$

Така конвенція відповідає (x) на схід і (y) на північ, де bearing відлічується від півночі. Код: [`dispersion.py:790-793`](../apps/simulation-worker/services/dispersion.py#L790).

### Вертикальний профіль швидкості

Вітер масштабується логарифмічним профілем поверхневого шару:

$$
f(z)=
\frac{\ln\left((z+z_0)/z_0\right)}
{\ln\left((z_{ref}+z_0)/z_0\right)},
$$

$$
u(z)=u_0f(z),
\qquad
v(z)=v_0f(z).
$$

Код обрізає (f(z)) знизу нулем. Профіль залежить від `wind_reference_height_m` і `roughness_m`; він не є результатом окремого розв'язання пограничного шару. Реалізація: [`dispersion.py:794-805`](../apps/simulation-worker/services/dispersion.py#L794).

### Часова схема та вибір кроку

Код використовує явний крок Ейлера. Спочатку задається оцінка:

$$
V_{max}=\max\left(\max_k|u_k|,\max_k|v_k|,0.2\right),
$$

$$
\Delta t_0=\min\left(0.35\frac{\Delta x}{V_{max}},10\right).
$$

Кількість кроків:

$$
N=\operatorname{clip}\left(\left\lceil\frac{T}{\Delta t_0}\right\rceil,1,300\right),
\qquad
\Delta t=\frac{T}{N}.
$$

Це практичне обмеження для інтерактивного розрахунку. Код не перевіряє окремо повну умову стабільності дифузійного члена, яка для явної 3D схеми залежить від $K_h$, $K_v$, $\Delta x$ та $\Delta z$. Тому наведене правило не є доведеною умовою стабільності для всіх параметрів.

### Upwind-апроксимація адвекції

Для осі (x) використовується одностороння похідна за напрямком вітру:

$$
D_x^{up}C_{kji}=
\begin{cases}
\dfrac{C_{kji}-C_{kj,i-1}}{\Delta x}, & u_k\ge0,\[6pt]
\dfrac{C_{kj,i+1}-C_{kji}}{\Delta x}, & u_k<0.
\end{cases}
$$

Для осі (y):

$$
D_y^{up}C_{kji}=
\begin{cases}
\dfrac{C_{kji}-C_{k,j-1,i}}{\Delta x}, & v_k\ge0,\[6pt]
\dfrac{C_{k,j+1,i}-C_{kji}}{\Delta x}, & v_k<0.
\end{cases}
$$

Адвективний оператор:

$$
A_{kji}=u_kD_x^{up}C_{kji}+v_kD_y^{up}C_{kji}.
$$

Ця схема є першопорядковою upwind-апроксимацією. Вона проста й стійкіша за центральну різницю для переносу, але має чисельну дифузію.

### Скінченнорізницеві дифузійні оператори

Горизонтальний лапласіан:

$$
L_hC_{kji}=
\frac{C_{kj,i-1}+C_{kj,i+1}+C_{k,j-1,i}+C_{k,j+1,i}-4C_{kji}}{\Delta x^2}.
$$

Вертикальний лапласіан:

$$
L_vC_{kji}=
\frac{C_{k-1,ji}+C_{k+1,ji}-2C_{kji}}{\Delta z^2}.
$$

Дифузійний внесок дорівнює $K_hL_hC+K_vL_vC$. Коефіцієнти є сталими для всього сценарію і беруться з `horizontal_diffusivity_m2_s` та `vertical_diffusivity_m2_s`.

### Повний дискретний крок

До врахування джерела кожен voxel оновлюється за формулою:

$$
\widetilde C^{n+1}_{kji}=
C^n_{kji}+\Delta t\left(-A^n_{kji}+K_hL_hC^n_{kji}+K_vL_vC^n_{kji}\right).
$$

Після цього застосовуються обмеження:

$$
C^{n+1}_{kji}=\max(\widetilde C^{n+1}_{kji},0),
$$

$$
C^{n+1}_{kji}=0\quad\text{для}\quad B_{kji}=1
\quad\text{або}\quad M_{ij}=0.
$$

Обрізання від'ємних значень є чисельним захистом, а не частиною неперервного PDE.

### Нормалізація і відбір voxel для відповіді API

Для візуалізації код не повертає всю 3D-матрицю. Спочатку формується набір ненульових значень:

$$
C_+=\{C_{kji}:C_{kji}>10^{-9}\}.
$$

Масштаб сценарію:

$$
C_{max}=
\min\left(\operatorname{percentile}_{99.5}(C_+),\max(C_+)\right).
$$

Пороговий voxel:

$$
C_{kji}\ge0.03C_{max},
\qquad B_{kji}=0.
$$

Якщо кандидатів більше 20 000, код залишає 20 000 найбільших за $C$. Нормалізоване значення для frontend:

$$
C_{norm}=\frac{C}{C_{max}}.
$$

Для ground field береться вертикальний індекс:

$$
k_{ground}=\operatorname{clip}\left(\left\lfloor\frac{2}{\Delta z}\right\rfloor,0,n_z-1\right).
$$

Ці операції змінюють представлення результату, але не сам розв'язок PDE.

### Граничні умови

Для адвекції `_horizontal_neighbor` підставляє нуль за межами горизонтальної grid. Це реалізує нульовий ghost-cell на межі для використаної upwind-різниці: зовнішній потік не надходить у grid, але точна консервативна open-boundary схема не реалізована.

Для дифузії `_neumann_neighbor` копіює крайове значення:

$$
C_{outside}=C_{boundary},
$$

що відповідає нульовому нормальному градієнту для зовнішньої прямокутної межі. Кругова маска після цього примусово зануляє клітинки поза кругом, тобто її поведінка є абсорбуючою. Для будівель також немає окремого no-flux boundary condition: значення voxel зануляються, але сусідні дифузійні stencil-и все одно працюють.

### Точкове джерело

Об'єм voxel:

$$
V_{cell}=\Delta x^2\Delta z.
$$

Для кроку (n) активна тривалість ін'єкції:

$$
\Delta t_s=\max\left(0,\min\left(\Delta t,T_s-n\Delta t\right)\right).
$$

Доданий до джерельної клітинки скаляр:

$$
\Delta C_s=\frac{Q\Delta t_s}{V_{cell}}.
$$

У неперервному записі це відповідає:

$$
S(x,y,z,t)=\frac{Q}{V_{cell}}

\mathbf{1}_{source\ cell}\mathbf{1}_{0\le t<T_s}.
$$

Джерело є point-in-cell approximation: викид не розподіляється по гаусовому ядру, площі труби або поверхні дороги. Якщо розрахункова клітинка джерела потрапила в будівлю, код переносить джерело до першого доступного voxel або до найближчої доступної клітинки за евристичною відстанню:

$$
d^2=(k-k_s)^2\cdot0.25+(j-j_s)^2+(i-i_s)^2.
$$

## Street canyon модель

### Виявлення каньйону

SQL-представлення [`02_create_street_canyons.sql`](../apps/api-gateway/prisma/spatial_scripts/02_create_street_canyons.sql) бере ширину дороги $W$, середню висоту прилеглих будівель $H$ та обчислює:

$$
\rho_{HW}=\frac{H}{W}.
$$

Каньйон потрапляє до матеріалізованого view, якщо:

$$
\frac{H}{W}\ge1.5.
$$

Ширина дороги, якщо вона відсутня в OSM, підставляється евристично за типом дороги. Геометрія каньйону для grid розширюється буфером ширини $W/2$.

### Напівемпірична концентрація каньйону

Після завершення PDE-циклу для клітинок каньйону джерела код обчислює:

$$
u_H=\sqrt{u(z_H)^2+v(z_H)^2},
$$

$$
C_{canyon}(z)=C_{bg}(z)+\frac{Q}{u_HW}\exp\left(-\frac{z}{H}\right).
$$

Поправка застосовується лише для каньйону джерела і лише коли $H/W\ge1.5$. Вона є постобробкою: доданий член не входить у часове рівняння і не переноситься наступними кроками PDE.

Для кожного canyon ID API зберігає найбільше значення серед усіх його grid-клітинок і вертикальних рівнів:

$$
C_{canyon,id}=\max_{(i,j,k)\in id} C_{canyon,kji}.
$$

Важлива перевірка одиниць: якщо $Q$ має `g/s`, $u_H$ - `m/s`, а $W$ - `m`, то $Q/(u_HW)$ має `g/m2`, а не `g/m3`. Код додає цей вираз до поля, яке маркується як `g/m3`. Тому це напівемпірична інтенсивність, що потребує окремої калібровки або додаткового масштабу перед кількісною інтерпретацією.

## Оцінка експозиції та будівельного ризику

### Поле експозиції

Після розрахунку код формує локальне поле, беручи максимум з voxel і його сусідів:

$$
E_{kji}=\max\left(
C_{kji},C_{kj,i-1},C_{kj,i+1},C_{k,j-1,i},C_{k,j+1,i},C_{k-1,ji}
\right).
$$

Це не інтегральне поле концентрації, а max-neighborhood proxy, який розширює контакт плюму з будівлею на один горизонтальний/верхній сусідній voxel.

### Вертикальна доза на клітинку

Для будівлі висотою $H_b$ і клітинки footprint:

$$
D_{cell}=\sum_{k=0}^{\lfloor H_b/\Delta z\rfloor}E_{kji}\Delta z.
$$

Для будівлі з $N_b$ зайнятими footprint-клітинками:

$$
\overline D_b=\frac1{N_b}\sum_{cell\in b}D_{cell}.
$$

### Евристична кількість мешканців

$$
P_b=\frac{A_bH_b}{75}.
$$

Тут $A_b$ - площа footprint у `m2`, $H_b$ - висота в `m`, а 75 - припущення про 75 `m3` на одну особу. Це не дані про фактичну заселеність.

### Індекс building risk

$$
R_b=\overline D_bP_b.
$$

Код повертає цей індекс лише якщо $\overline{D}_b>10^{-6}$. Значення не є клінічним ризиком, смертністю, нормативною дозою або доведеним показником здоров'я.

## Візуальні wind streamlines

`_build_wind_streamlines` не інтегрує реальне поле швидкості. Він будує візуальний guide для однорідного boundary wind:

$$
\mathbf d=(\sin\theta,\cos\theta),
\qquad
\mathbf d_\perp=(-\cos\theta,\sin\theta).
$$

Використовуються 17 поперечних offsets:

$$
o_l\in\operatorname{linspace}(-0.82R,0.82R,17).
$$

Початкова точка кожної лінії:

$$
\mathbf p_0=\mathbf c-\mathbf d\left(0.98\sqrt{R^2-o_l^2}\right)+\mathbf d_\perp o_l.
$$

Наступний крок без перешкоди:

$$
\mathbf p_{m+1}=\mathbf p_m+\mathbf d\Delta x.
$$

Якщо наступна клітинка містить будівлю вище за display height, код пробує зміщення вздовж (mathbf d_\perp) на (\pm1,\pm2,\pm3) клітинки. Це детермінована евристика обходу перешкод і не є CFD streamline, solution of ODE або фізичною моделлю рециркуляції.

## Зворотне трасування частинок

### Зворотна швидкість

У [`calculate_reverse_trajectory`](../apps/simulation-worker/services/trajectory.py#L8) спочатку обчислюються ті самі компоненти прямого вітру:

$$
u=U\sin\theta_{to},
\qquad
v=U\cos\theta_{to}.
$$

Для reverse trajectory:

$$
u_{rev}=-u,
\qquad
v_{rev}=-v.
$$

### Дискретний random walk

Для кожної з 150 частинок при (Delta t=5) секунд:

$$
\Delta x_n=(u_{rev}+\varepsilon_x)\Delta t,
\qquad
\Delta y_n=(v_{rev}+\varepsilon_y)\Delta t,
$$

де:

$$
\varepsilon_x,\varepsilon_y\sim\mathcal N(0,1.5^2).
$$

Позиція оновлюється явним кроком:

$$
x_{n+1}=x_n+\Delta x_n,
\qquad
y_{n+1}=y_n+\Delta y_n.
$$

Це random walk з гаусівським шумом у швидкості. Код не задає окремий коефіцієнт турбулентної дифузії і не калібрує шум за виміряною дисперсією. Якщо трактувати шум як SDE-дискретизацію, ефективний масштаб дифузії на одну горизонтальну вісь був би порядку $\sigma^2\Delta t/2$, але ця величина не використовується кодом як явний параметр моделі.

### Переведення назад у longitude/latitude

$$
\mathrm{lat}_n=\mathrm{lat}_0+\frac{y_n}{111320},
\qquad
\mathrm{lng}_n=\mathrm{lng}_0+\frac{x_n}{111320\cos(\mathrm{lat}_0\pi/180)}.
$$

Часова координата для анімації:

$$
t_n=n\Delta t.
$$

### Обхід будівель

Будівля вважається перешкодою, якщо висота grid у цільовій клітинці більша за 5 метрів. Код не відбиває частинку за законом відбиття. Він пробує зберегти одну координату, якщо рух уздовж іншої веде у вільну клітинку; якщо це неможливо, залишає частинку на попередній позиції. Це collision heuristic.

Радіус області траєкторії:

$$
R_{traj}=\operatorname{clip}(1.5UT,1000,4000).
$$

## Загальноміська wind-aware IDW

### Формування grid

Для середньої широти $\bar\varphi$ код оцінює 100 метрів у градусах:

$$
\Delta\varphi=\frac{100}{111000},
\qquad
\Delta\lambda=\frac{100}{111000\cos(\bar\varphi\pi/180)}.
$$

Це локальна flat-earth апроксимація. Вона не використовується для точних геодезичних вимірювань.

### Вибір показника якості повітря

Для кожного поста:

$$
q_p=
\begin{cases}
PM2.5_p, & \text{якщо доступний},\\
NO2_p, & \text{інакше якщо доступний},\\
PM10_p, & \text{інакше якщо доступний},\\
10, & \text{якщо всі три відсутні}.
\end{cases}
$$

Число 10 є fallback для демонстрації, а не оцінкою вимірювання.

### Відстань і кут відносно вітру

Для grid point (g) і поста (p):

$$
dx=(\lambda_g-\lambda_p)\cos\bar\varphi,
\qquad
dy=\varphi_g-\varphi_p,
$$

$$
d_p=\sqrt{dx^2+dy^2}.
$$

Напрямок від поста до grid point:

$$
\alpha_p=\operatorname{atan2}(dx,dy).
$$

Кутова різниця з напрямком руху вітру:

$$
\theta_p=\min\left(|\theta_{to}-\alpha_p|,360^\circ-|\theta_{to}-\alpha_p|\right).
$$

### Вітровий штраф і IDW вага

Коефіцієнт штрафу:

$$
a_p=2U_p,
\qquad
P_p=1+a_p\sin^2\left(\frac{\theta_p}{2}\right).
$$

Скоригована відстань і вага:

$$
\widetilde d_p=d_pP_p,
\qquad
w_p=\frac1{\widetilde d_p^2}.
$$

Інтерпольоване значення:

$$
\widehat q(g)=\frac{\sum_p w_pq_p}{\sum_pw_p}.
$$

Це inverse-distance weighting з анізотропним кутовим штрафом. Коефіцієнт $a_p=2U_p$ використовується як числова евристика: у поточному коді він не має окремого розмірнісного масштабу, тому вираз $1+a_p\sin^2(...)$ не є строго безрозмірним у фізичному сенсі.

## Найближчі моніторингові пости

`get_nearest_posts` ([рядок 4](../apps/simulation-worker/controllers/getNearestPost.py#L4)) використовує PostGIS `ST_DWithin` і `ST_Distance` після приведення геометрій до `geography`. Це дає відстань у метрах на геодезичній моделі PostGIS, а не за локальною формулою `111320`.

Функція повертає всі пости в радіусі (R):

$$
d_{geo}(p,q)\le R.
$$

Пости сортуються за $d_{geo}$ у зростаючому порядку. Формула геодезичної відстані прихована всередині PostGIS і не реалізована в коді проєкту.

## Візуальні математичні перетворення frontend

Ці формули впливають на відображення, але не змінюють результат фізичного або просторового розрахунку.

### Нормалізація

Базова операція:

$$
\operatorname{clip}(x,0,1)=\min(1,\max(0,x)).
$$

Вона використовується для плюму, heatmap, building risk та canyon concentration.

### Колір плюму

Для $s=\operatorname{clip}(value,0,1)$ [`plumeColor`](../apps/frontend/src/utils.ts#L3) повертає:

$$
R=\operatorname{round}(40+215s),
quad
G=\operatorname{round}(180-140s),
quad
B=\operatorname{round}(255-220s),
quad
A=\operatorname{round}(35+200s).
$$

### Колір теплового поля

[`heatColor`](../apps/frontend/src/utils.ts#L13) використовує шість stop-ів:

$$
[(45,15,100,45),
(94,28,154,95),
(193,35,104,155),
(244,99,38,205),
(255,213,58,235),
(255,247,170,245)].
$$

Для (n=5):

$$
s'=5s,
\qquad
i=\min(3,\lfloor s'\rfloor),
\qquad
r=s'-i.
$$

Якщо $c_i$ та $c_{i+1}$ - сусідні кольори, кожен канал обчислюється лінійною інтерполяцією:

$$
c=(1-r)c_i+rc_{i+1}.
$$

### Колір building risk

Для будівлі:

$$
s=\operatorname{clip}\left(\frac{risk}{maxRisk},0,1\right),
$$

$$
R=\operatorname{round}(255-35s),
\quad
G=\operatorname{round}(190-170s),
\quad
B=\operatorname{round}(60s),
\quad
A=255.
$$

### Висота street canyon у frontend

Для canyon concentration $c$ та $c_{max}$:

$$
s=\operatorname{clip}\left(\frac{c}{c_{max}},0,1\right),
\qquad
height=10+150s.
$$

Колір canyon:

$$
R=255,
\quad
G=\operatorname{round}(255(1-s)),
\quad
B=0,
\quad
A=\operatorname{round}(50+200s).
$$

Реалізація: [`useMapLayers.ts:77-87`](../apps/frontend/src/hooks/useMapLayers.ts#L77).

### Декодування terrain RGB

Конфігурація [`ELEVATION_DECODER`](../apps/frontend/src/utils.ts#L71) задає формулу:

$$
elevation=256R+G+\frac{B}{256}-32768.
$$

Це декодер кольорового raster tile, а не частина PDE.

### Векторні tile координати

Для перевірки координат tile API використовує стандартну кількість tile по осі:

$$
N_{tiles}(z)=2^z,
\qquad
0\le x,y<N_{tiles}(z).
$$

Це використовується в `SpatialController` для будівельних і canyon tiles ([`spatial.controller.ts:17-23`](../apps/api-gateway/src/spatial/spatial.controller.ts#L17)).

## Синтетичні спостереження

`generate_monitoring_observations` у [`main.py`](../apps/simulation-worker/main.py#L72) створює демонстраційні дані рівномірним розподілом:

$$
X\sim\operatorname{Uniform}(a,b),
\qquad
X_{stored}=\operatorname{round}(X,2).
$$

Поточні діапазони включають вітер (0.3-8) `m/s`, температуру (15-40) `C`, PM2.5 (5-30), NO2 (5-60), PM10 (10-80), CO2 (400-600) ppm та вологість (40-70\%). `background_temp_c` отримує додаткове шумове відхилення $\operatorname{Uniform}(-1,1)$. Це генератор тестових даних, а не статистична модель атмосферних спостережень.

## Що не реалізовано як математична модель

У поточному коді немає:

- формальних theorem/proof блоків або доведених властивостей збіжності;
- розв'язання Нав'є-Стокса і pressure-velocity coupling;
- просторово змінного тензора турбулентної дифузії;
- фізичної buoyancy-моделі для heat mode;
- хімічних реакцій, decay, deposition або sedimentation;
- building-resolving CFD з рециркуляцією між будинками;
- коректної консервативної treatment of obstacle fluxes;
- оцінки похибки, доведення стабільності для всіх допустимих параметрів;
- калібрування canyon поправки та random walk за вимірюваннями;
- перевіреного населення або фактичної експозиції мешканців.

Тому результати слід описувати як сценарний reduced-order prototype. Формули в цьому документі відтворюють поточну реалізацію, але сам факт наявності формули не є доказом фізичної точності без benchmark і польової валідації.

## Джерела реалізації

- [`apps/simulation-worker/services/dispersion.py`](../apps/simulation-worker/services/dispersion.py)
- [`apps/simulation-worker/services/city_idw.py`](../apps/simulation-worker/services/city_idw.py)
- [`apps/simulation-worker/services/trajectory.py`](../apps/simulation-worker/services/trajectory.py)
- [`apps/simulation-worker/controllers/getNearestPost.py`](../apps/simulation-worker/controllers/getNearestPost.py)
- [`apps/api-gateway/prisma/spatial_scripts/02_create_street_canyons.sql`](../apps/api-gateway/prisma/spatial_scripts/02_create_street_canyons.sql)
- [`apps/frontend/src/utils.ts`](../apps/frontend/src/utils.ts)
- [`apps/frontend/src/hooks/useMapLayers.ts`](../apps/frontend/src/hooks/useMapLayers.ts)

