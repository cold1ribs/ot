[Отчет УП СИС 2026 Коновалова Настя.docx](https://github.com/user-attachments/files/35072109/2026.docx)
[Отчет УП СИС 2026 Коновалова Настя.docx](https://github.com/user-attachments/files/35074102/2026.docx)

about 
 <!-- Интерактивная карта Яндекс.Карт -->
    <div style="border-radius: 12px; overflow: hidden; border: 1px solid #ffd1df; margin-top: 15px;"> 
   <script type="text/javascript" charset="utf-8" async src="https://api-maps.yandex.ru/services/constructor/1.0/js/?um=constructor%3Aebdcd603c6d35451ae6a4d5725a95319a335f91b66c035fa3078c67d7143a56a&amp;width=1150&amp;height=600&amp;lang=ru_RU&amp;scroll=true"></script>
    </div>
</div>


Этап 1. Проектирование и заполнение базы данных

Вам понадобятся две таблицы: users (на которую ссылается внешний ключ) и notes.

1. SQL-запрос для создания таблиц

sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    login VARCHAR(100) NOT NULL
);

CREATE TABLE notes (
    id VARCHAR(50) PRIMARY KEY, -- или INT, в примере на фото id строковый: "00001"
    title VARCHAR(255) NOT NULL,
    content TEXT,
    id_user INT NOT NULL,
    created_at DATE NOT NULL,
    FOREIGN KEY (id_user) REFERENCES users(id)
);
Используйте код с осторожностью.

2. Добавление тестовых данных (минимум 3–5 записей)

sql
INSERT INTO users (id, login) VALUES 
(1, 'user25'),
(2, 'alex_dev');

INSERT INTO notes (id, title, content, id_user, created_at) VALUES
('00001', 'Конференция ИТ', 'Содержимое заметки 1', 1, '2027-04-15'),
('00002', 'План на неделю', 'Купить продукты и сдать отчет', 2, '2027-03-15'),
('00003', 'Идеи для проекта', 'Сделать REST API для заметок', 1, '2027-05-01'),
('00004', 'Список книг', 'Чистый код, Совершенный код', 2, '2027-05-10');
Используйте код с осторожностью.



using System;
using System.Data;
using System.Data.SqlClient;
using System.Windows.Forms;

namespace MasterskayaKukol
{
    public partial class frmTableView : Form
    {
        // Укажи свое имя сервера из SSMS, если оно отличается от .\SQLEXPRESS
        string connString = @"Data Source=.\SQLEXPRESS;Initial Catalog=MasterskayaKukol;Integrated Security=True";
        string tableName;
        SqlDataAdapter adapter;
        DataTable table;

        public frmTableView(string title, string sqlTableName)
        {
            InitializeComponent();
            this.Text = title;
            this.tableName = sqlTableName;
        }

        private void frmTableView_Load(object sender, EventArgs e)
        {
            // Подписываем кнопки на русском на случай, если в свойствах остались старые имена
            btnAdd.Text = "Добавить";
            btnEdit.Text = "Редактировать";
            btnDelete.Text = "Удалить";

            // Разграничение прав доступа для Менеджера
            if (frmLogin.UserRole == "Менеджер")
            {
                dgvData.AllowUserToDeleteRows = false;
                btnDelete.Enabled = false;

                if (tableName == "Doll_Types" || tableName == "Materials" || tableName == "Masters")
                {
                    dgvData.ReadOnly = true;
                    btnAdd.Enabled = false;
                    btnEdit.Enabled = false;
                    btnSave.Enabled = false;
                }
            }

            LoadData();
        }

        private void LoadData()
        {
            try
            {
                using (SqlConnection conn = new SqlConnection(connString))
                {
                    adapter = new SqlDataAdapter($"SELECT * FROM {tableName}", conn);
                    SqlCommandBuilder builder = new SqlCommandBuilder(adapter);
                    table = new DataTable();
                    adapter.Fill(table);

                    dgvData.Columns.Clear();
                    dgvData.AutoGenerateColumns = true;
                    dgvData.DataSource = table;

                    // Прячем столбец с автоинкрементным ID, чтобы пользователь случайно не менял его руками
                    if (dgvData.Columns.Count > 0)
                        dgvData.Columns[0].ReadOnly = true;

                    // Если открыт Журнал заказов — подменяем цифры на выпадающие списки с ФИО и типом куклы
                    if (tableName == "Orders")
                    {
                        ReplaceWithComboBox("ID_Client", "ФИО клиента", "SELECT ID_Client, Full_Name FROM Clients", "Full_Name", "ID_Client", conn);
                        ReplaceWithComboBox("ID_Master", "ФИО кукольника", "SELECT ID_Master, Full_Name FROM Masters", "Full_Name", "ID_Master", conn);
                        ReplaceWithComboBox("ID_Doll_Type", "Тип куклы", "SELECT ID_Doll_Type, Type_Name FROM Doll_Types", "Type_Name", "ID_Doll_Type", conn);
                    }
                }
            }
            catch (Exception ex)
            {
                MessageBox.Show("Ошибка загрузки данных: " + ex.Message, "Ошибка БД", MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
        }

        private void ReplaceWithComboBox(string colName, string headerText, string query, string displayMember, string valueMember, SqlConnection conn)
        {
            // Ищем столбец без учета регистра букв
            DataGridViewColumn targetCol = null;
            foreach (DataGridViewColumn col in dgvData.Columns)
            {
                if (col.Name.Equals(colName, StringComparison.OrdinalIgnoreCase))
                {
                    targetCol = col;
                    break;
                }
            }

            if (targetCol == null) return;

            int index = targetCol.Index;
            string realDataProperty = targetCol.DataPropertyName;
            dgvData.Columns.Remove(targetCol);

            SqlDataAdapter refAdapter = new SqlDataAdapter(query, conn);
            DataTable refTable = new DataTable();
            refAdapter.Fill(refTable);

            DataGridViewComboBoxColumn combo = new DataGridViewComboBoxColumn();
            combo.Name = realDataProperty;
            combo.HeaderText = headerText;
            combo.DataPropertyName = realDataProperty;
            combo.DataSource = refTable;
            combo.DisplayMember = displayMember;
            combo.ValueMember = valueMember;
            combo.DisplayStyle = DataGridViewComboBoxDisplayStyle.DropDownButton;
            combo.FlatStyle = FlatStyle.Flat;

            dgvData.Columns.Insert(index, combo);
        }

        // Кнопка "Добавить"
        private void btnAdd_Click(object sender, EventArgs e)
        {
            if (dgvData.ReadOnly) return;

            dgvData.Focus();
            int newRowIndex = dgvData.Rows.Count - 1;
            if (newRowIndex >= 0 && dgvData.Columns.Count > 1)
            {
                dgvData.CurrentCell = dgvData.Rows[newRowIndex].Cells[1];
                dgvData.BeginEdit(true);
            }
        }

        // Кнопка "Редактировать"
        private void btnEdit_Click(object sender, EventArgs e)
        {
            if (dgvData.ReadOnly) return;

            if (dgvData.CurrentCell != null && !dgvData.CurrentCell.ReadOnly)
            {
                dgvData.Focus();
                dgvData.BeginEdit(true);
            }
            else
            {
                MessageBox.Show("Выберите ячейку для редактирования!", "Внимание", MessageBoxButtons.OK, MessageBoxIcon.Warning);
            }
        }

        // Кнопка "Удалить" (сразу удаляет и сохраняет в БД)
        private void btnDelete_Click(object sender, EventArgs e)
        {
            if (dgvData.CurrentRow == null || dgvData.CurrentRow.IsNewRow)
            {
                MessageBox.Show("Выберите строку для удаления!", "Внимание", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            if (MessageBox.Show("Удалить выбранную запись из базы данных?", "Подтверждение", MessageBoxButtons.YesNo, MessageBoxIcon.Question) == DialogResult.Yes)
            {
                dgvData.Rows.Remove(dgvData.CurrentRow);
                SaveToDatabase(false);
            }
        }

        // Кнопка "Сохранить изменения в БД"
        private void btnSave_Click(object sender, EventArgs e)
        {
            SaveToDatabase(true);
        }

        private void SaveToDatabase(bool showMessage)
        {
            try
            {
                // Завершаем редактирование текущей ячейки, чтобы данные попали в таблицу
                dgvData.EndEdit();
                this.BindingContext[table].EndCurrentEdit();

                using (SqlConnection conn = new SqlConnection(connString))
                {
                    adapter = new SqlDataAdapter($"SELECT * FROM {tableName}", conn);
                    SqlCommandBuilder builder = new SqlCommandBuilder(adapter);
                    adapter.Update(table);

                    // Перезагружаем таблицу, чтобы подтянуть новый ID и дату сборки от триггера
                    LoadData();

                    if (showMessage)
                        MessageBox.Show("Данные успешно сохранены в базу данных!", "Готово", MessageBoxButtons.OK, MessageBoxIcon.Information);
                }
            }
            catch (Exception ex)
            {
                MessageBox.Show("Ошибка при сохранении в БД:\n" + ex.Message, "Ошибка", MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
        }
    }
}

<?php require_once 'config.php'; include 'header.php'; ?>

<h1>Каталог кукол и игрушек</h1>
<p>Выберите модель куклы или отфильтруйте по уровню сложности изготовления.</p>

<div class="form-group" style="max-width: 320px; margin-top: 1.5rem;">
    <label>Фильтр по сложности изготовления:</label>
    <select onchange="filterDolls(this.value)">
        <option value="all">Все уровни сложности</option>
        <option value="1">Уровень 1</option>
        <option value="2">Уровень 2</option>
        <option value="3">Уровень 3</option>
        <option value="4">Уровень 4</option>
        <option value="5">Уровень 5</option>
        <option value="6">Уровень 6</option>
        <option value="8">Уровень 8</option>
        <option value="9">Уровень 9</option>
    </select>
</div>

<div class="products" id="dolls-list" style="display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 2rem; margin-top: 1.5rem;">
    <?php include 'get_products.php'; ?>
</div>

<script>
function filterDolls(complexity) {
    fetch('get_products.php?complexity=' + complexity)
        .then(response => response.text())
        .then(html => {
            document.getElementById('dolls-list').innerHTML = html;
        });
}
</script>

<?php include 'footer.php'; ?>

пр

<?php
require_once 'config.php';

// Проверка авторизации пользователя
if (!isset($_SESSION['user_id'])) {
    if ($_SERVER['REQUEST_METHOD'] === 'POST') {
        echo 'need_login';
        exit;
    } else {
        header("Location: login.php");
        exit;
    }
}

// Получаем ID куклы (поддерживает и POST из методички, и переход по ссылке GET)
$id_doll_type = intval($_POST['id_doll_type'] ?? $_POST['product_id'] ?? $_GET['id'] ?? 0);

if ($id_doll_type > 0) {
    // Инициализация корзины в сессии
    if (!isset($_SESSION['cart'])) {
        $_SESSION['cart'] = [];
    }

    // Добавление куклы в корзину (увеличиваем количество, если уже есть)
    if (isset($_SESSION['cart'][$id_doll_type])) {
        $_SESSION['cart'][$id_doll_type]++;
    } else {
        $_SESSION['cart'][$id_doll_type] = 1;
    }

    if ($_SERVER['REQUEST_METHOD'] === 'POST') {
        echo 'success';
    } else {
        header("Location: cart.php");
    }
    exit;
} else {
    echo 'error';
}
?>

проии


<?php
require_once 'config.php';

$error = '';
$success = '';

if ($_POST) {
    $database = new Database();
    $db = $database->getConnection();

    $full_name = trim($_POST['full_name']);
    $phone = trim($_POST['phone']);
    $email = trim($_POST['email']);
    $password = $_POST['password'];
    $confirm_password = $_POST['confirm_password'];

    // Проверка паролей
    if ($password !== $confirm_password) {
        $error = 'Пароли не совпадают!';
    } else {
        // Проверка существования email в таблице clients
        $check_query = "SELECT id_client FROM clients WHERE email = :email";
        $check_stmt = $db->prepare($check_query);
        $check_stmt->bindParam(':email', $email);
        $check_stmt->execute();

        if ($check_stmt->rowCount() > 0) {
            $error = 'Пользователь с таким email уже существует!';
        } else {
            // Важно: в phpMyAdmin для таблицы clients поле password должно быть VARCHAR(255)
            $hashed_password = password_hash($password, PASSWORD_DEFAULT);

            $query = "INSERT INTO clients (full_name, phone, email, password) VALUES (:full_name, :phone, :email, :password)";
            $stmt = $db->prepare($query);
            $stmt->bindParam(':full_name', $full_name);
            $stmt->bindParam(':phone', $phone);
            $stmt->bindParam(':email', $email);
            $stmt->bindParam(':password', $hashed_password);

            if ($stmt->execute()) {
                $success = 'Регистрация успешна! <a href="login.php">Войти</a>';
            } else {
                $error = 'Ошибка регистрации! Попробуйте позже.';
            }
        }
    }
}

include 'header.php';
?>

<h1 style="text-align: center;">Регистрация</h1>

<?php if ($error): ?>
    <div class="alert alert-error"><?php echo $error; ?></div>
<?php endif; ?>

<?php if ($success): ?>
    <div class="alert alert-success"><?php echo $success; ?></div>
<?php endif; ?>

<div style="max-width: 500px; margin: 0 auto;">
    <form method="POST" action="">
        <div class="form-group">
            <label for="full_name">ФИО:</label>
            <input type="text" id="full_name" name="full_name" value="<?php echo $_POST['full_name'] ?? ''; ?>" required>
        </div>

        <div class="form-group">
            <label for="phone">Телефон:</label>
            <input type="text" id="phone" name="phone" value="<?php echo $_POST['phone'] ?? ''; ?>" required>
        </div>

        <div class="form-group">
            <label for="email">Email:</label>
            <input type="email" id="email" name="email" value="<?php echo $_POST['email'] ?? ''; ?>" required>
        </div>

        <div class="form-group">
            <label for="password">Пароль:</label>
            <input type="password" id="password" name="password" required>
        </div>

        <div class="form-group">
            <label for="confirm_password">Подтвердите пароль:</label>
            <input type="password" id="confirm_password" name="confirm_password" required>
        </div>

        <button type="submit" class="btn">Зарегистрироваться</button>
    </form>

    <p style="text-align: center; margin-top: 1rem;">
        Уже есть аккаунт? <a href="login.php">Войти</a>
    </p>
</div>

<?php include 'footer.php'; ?>


профайле 


<?php
require_once 'config.php';

if (!isset($_SESSION['user_id'])) {
    header('Location: login.php');
    exit;
}

$database = new Database();
$db = $database->getConnection();

// Получаем информацию о клиенте из таблицы clients
$user_query = "SELECT * FROM clients WHERE id_client = :user_id";
$user_stmt = $db->prepare($user_query);
$user_stmt->bindParam(':user_id', $_SESSION['user_id']);
$user_stmt->execute();
$user = $user_stmt->fetch(PDO::FETCH_ASSOC);

// Получаем историю заказов клиента из таблиц orders, doll_types и masters
$orders_query = "SELECT o.*, d.type_name, d.work_cost, m.full_name AS master_name
                 FROM orders o
                 LEFT JOIN doll_types d ON o.id_doll_type = d.id_doll_type
                 LEFT JOIN masters m ON o.id_master = m.id_master
                 WHERE o.id_client = :user_id
                 ORDER BY o.order_datetime DESC";
$orders_stmt = $db->prepare($orders_query);
$orders_stmt->bindParam(':user_id', $_SESSION['user_id']);
$orders_stmt->execute();
?>

<?php include 'header.php'; ?>

<h1>Личный кабинет</h1>

<div style="display: grid; grid-template-columns: 1fr 2fr; gap: 2rem; margin-top: 1.5rem;">
    <div>
        <div class="product-card">
            <h2>Профиль клиента</h2>
            <p><strong>ФИО:</strong> <?php echo htmlspecialchars($user['full_name']); ?></p>
            <p><strong>Email:</strong> <?php echo htmlspecialchars($user['email']); ?></p>
            <p><strong>Телефон:</strong> <?php echo htmlspecialchars($user['phone']); ?></p>

            <div style="margin-top: 1.5rem;">
                <a href="logout.php" class="btn btn-danger">Выйти из аккаунта</a>
            </div>
        </div>
    </div>

    <div>
        <div class="product-card">
            <h2>История заказов</h2>

            <?php if ($orders_stmt->rowCount() > 0): ?>
                <?php while ($order = $orders_stmt->fetch(PDO::FETCH_ASSOC)): ?>
                    <div style="border: 1.5px solid #ffd1df; background: #fffafb; padding: 1rem; margin-bottom: 1rem; border-radius: 12px;">
                        <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 0.5rem;">
                            <strong style="color: #c44569;">Заказ #<?php echo $order['id_order']; ?> — <?php echo htmlspecialchars($order['type_name']); ?></strong>
                            <span style="background: #f78fb3; color: #4a2c3a; padding: 0.3rem 0.8rem; border-radius: 20px; font-size: 0.85rem; font-weight: bold;">
                                <?php echo $order['completion_date'] ? 'Выполнен' : 'В работе'; ?>
                            </span>
                        </div>
                        <p><strong>Мастер:</strong> <?php echo htmlspecialchars($order['master_name']); ?></p>
                        <p><strong>Стоимость работы:</strong> <?php echo number_format($order['work_cost'], 0, ',', ' '); ?> руб.</p>
                        <p><strong>Дата оформления:</strong> <?php echo date('d.m.Y H:i', strtotime($order['order_datetime'])); ?></p>
                        <a href="product.php?id=<?php echo $order['id_doll_type']; ?>" class="btn" style="margin-top: 0.6rem; padding: 6px 14px; font-size: 0.85rem;">О модели куклы</a>
                    </div>
                <?php endwhile; ?>
            <?php else: ?>
                <p>У вас еще нет оформленных заказов.</p>
                <a href="catalog.php" class="btn">Перейти в каталог кукол</a>
            <?php endif; ?>
        </div>
    </div>
</div>

<?php include 'footer.php'; ?>
 карт 

<?php
require_once 'config.php';

if (!isset($_SESSION['user_id'])) {
    header('Location: login.php');
    exit;
}

// Инициализация корзины в сессии
if (!isset($_SESSION['cart'])) {
    $_SESSION['cart'] = [];
}

// Поддержка добавления в корзину через GET-ссылку (?add=ID)
if (isset($_GET['add'])) {
    $add_id = intval($_GET['add']);
    if ($add_id > 0) {
        $_SESSION['cart'][$add_id] = ($_SESSION['cart'][$add_id] ?? 0) + 1;
        header('Location: cart.php');
        exit;
    }
}
?>

<?php include 'header.php'; ?>

<h1>Корзина</h1>

<?php if (empty($_SESSION['cart'])): ?>
    <div class="product-card" style="text-align: center; padding: 3rem;">
        <h2>Корзина пуста</h2>
        <p style="margin: 1rem 0;">Добавьте модели кукол из каталога для оформления заказа</p>
        <a href="catalog.php" class="btn">Перейти в каталог</a>
    </div>
<?php else: ?>
    <div class="product-card">
        <table style="width: 100%; border-collapse: collapse;">
            <thead>
                <tr style="border-bottom: 2px solid #ffd1df;">
                    <th style="text-align: left; padding: 1rem;">Модель куклы</th>
                    <th style="text-align: center; padding: 1rem;">Стоимость работы</th>
                    <th style="text-align: center; padding: 1rem;">Количество</th>
                    <th style="text-align: center; padding: 1rem;">Сумма</th>
                    <th style="text-align: center; padding: 1rem;">Действия</th>
                </tr>
            </thead>
            <tbody>
                <?php
                $total = 0;
                $database = new Database();
                $db = $database->getConnection();

                foreach ($_SESSION['cart'] as $id_doll_type => $quantity):
                    $query = "SELECT * FROM doll_types WHERE id_doll_type = :id";
                    $stmt = $db->prepare($query);
                    $stmt->bindParam(':id', $id_doll_type);
                    $stmt->execute();
                    $doll = $stmt->fetch(PDO::FETCH_ASSOC);

                    if ($doll):
                        $subtotal = $doll['work_cost'] * $quantity;
                        $total += $subtotal;
                ?>
                <tr style="border-bottom: 1px solid #ffd1df;">
                    <td style="padding: 1rem;">
                        <strong><?php echo htmlspecialchars($doll['type_name']); ?></strong>
                    </td>
                    <td style="text-align: center; padding: 1rem;">
                        <?php echo number_format($doll['work_cost'], 0, ',', ' '); ?> руб.
                    </td>
                    <td style="text-align: center; padding: 1rem;">
                        <input type="number" value="<?php echo $quantity; ?>" min="1" max="10"
                               style="width: 65px; text-align: center; padding: 0.3rem; border: 1.5px solid #f8a5c2; border-radius: 8px;"
                               onchange="updateQuantity(<?php echo $id_doll_type; ?>, this.value)">
                    </td>
                    <td style="text-align: center; padding: 1rem; font-weight: bold; color: #e84393;">
                        <?php echo number_format($subtotal, 0, ',', ' '); ?> руб.
                    </td>
                    <td style="text-align: center; padding: 1rem;">
                        <button class="btn btn-danger" onclick="removeFromCart(<?php echo $id_doll_type; ?>)">Удалить</button>
                    </td>
                </tr>
                <?php endif; endforeach; ?>
            </tbody>
        </table>

        <div style="margin-top: 2rem; text-align: right;">
            <h2>Итого: <?php echo number_format($total, 0, ',', ' '); ?> руб.</h2>
            <div style="margin-top: 1rem;">
                <a href="checkout.php" class="btn" style="font-size: 1.1rem; padding: 0.8rem 2rem;">Оформить заказ</a>
            </div>
        </div>
    </div>
<?php endif; ?>

<script>
function updateQuantity(dollId, quantity) {
    fetch('update_cart.php', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/x-www-form-urlencoded',
        },
        body: 'id_doll_type=' + dollId + '&quantity=' + quantity
    })
    .then(response => response.json())
    .then(data => {
        if (data.success) {
            location.reload();
        }
    });
}

function removeFromCart(dollId) {
    if (confirm('Удалить куклу из корзины?')) {
        fetch('update_cart.php', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/x-www-form-urlencoded',
            },
            body: 'id_doll_type=' + dollId + '&quantity=0'
        })
        .then(response => response.json())
        .then(data => {
            if (data.success) {
                location.reload();
            }
        });
    }
}
</script>

<?php include 'footer.php'; ?>


ибдейт 

<?php
require_once 'config.php';
header('Content-Type: application/json');

if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['id_doll_type'])) {
    $id_doll_type = intval($_POST['id_doll_type']);
    $quantity = intval($_POST['quantity'] ?? 0);

    if ($quantity <= 0) {
        unset($_SESSION['cart'][$id_doll_type]);
    } else {
        $_SESSION['cart'][$id_doll_type] = $quantity;
    }

    echo json_encode(['success' => true]);
    exit;
}

echo json_encode(['success' => false]);
?>


надо 



<?php require_once 'config.php'; include 'header.php'; ?>

<h1>О мастерской кукол «Пандора»</h1>

<div style="background: #ffffff; border: 2px solid #ffd1df; border-radius: 16px; padding: 25px; box-shadow: 0 4px 12px rgba(247, 143, 179, 0.15); margin-top: 1.5rem;">
    <h2 style="margin-bottom: 10px; font-size: 1.3rem;">Наша история</h2>
    <p style="margin-bottom: 12px;">
        Наша мастерская создает уникальные коллекционные, фарфоровые и интерьерные куклы с 2018 года. Всё началось с небольшой семейной студии, где двое художников лепили первые шарнирные модели вручную и шили для них наряды из винтажных тканей.
    </p>
    <p style="margin-bottom: 20px;">
        Сегодня «Пандора» объединяет команду опытных мастеров-кукольников. Каждая кукла изготавливается по индивидуальным эскизам из экологически чистых и сертифицированных материалов: бисквитного фарфора, полимерной глины, натурального льна, хлопка и овечьей шерсти.
    </p>

    <h2 style="margin-bottom: 10px; font-size: 1.3rem;">Где мы находимся</h2>
    <p style="margin-bottom: 15px;">
        <strong>Адрес мастерской и шоурума:</strong> г. Котлас, ул. Невского, д. 15 (вход со двора, 2 этаж)<br>
        <strong>Режим работы:</strong> Пн–Сб с 10:00 до 19:00, Вс — выходной
    </p>

    <!-- Интерактивная карта Яндекс.Карт -->
    <div style="border-radius: 12px; overflow: hidden; border: 1px solid #ffd1df; margin-top: 15px;">
        <iframe src="https://yandex.ru" 
                width="100%" 
                height="350" 
                frameborder="0" 
                allowfullscreen="true" 
                style="display: block;">
        </iframe>
    </div>
</div>

<?php include 'footer.php'; ?>



