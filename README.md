
# gym-management-system
*serverjs #code:
const express = require('express');
const cors = require('cors');
const pool = require('./db');
require('dotenv').config();
const path = require('path');

const app = express();
app.use(cors());
app.use(express.json());
app.use(express.static(path.join(__dirname, 'frontend')));
// ===========================
//         CITY
// ===========================
app.get('/api/cities', async (req, res) => {
  try {
    const result = await pool.query('SELECT * FROM city ORDER BY city_id');
    res.json(result.rows);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.post('/api/cities', async (req, res) => {
  try {
    const { city_name, country } = req.body;
    const result = await pool.query(
      'INSERT INTO city (city_name, country) VALUES ($1, $2) RETURNING *',
      [city_name, country]
    );
    res.status(201).json(result.rows[0]);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.get('/api/gyms', async (req, res) => {
  try {
    const result = await pool.query(
      `SELECT g.*, c.city_name, c.country
       FROM gym g
       JOIN city c ON g.city_id = c.city_id
       ORDER BY g.gym_id`
    );
    res.json(result.rows);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.post('/api/gyms', async (req, res) => {
  try {
    const { gym_name, address, city_id } = req.body;
    const result = await pool.query(
      'INSERT INTO gym (gym_name, address, city_id) VALUES ($1, $2, $3) RETURNING *',
      [gym_name, address, city_id]
    );
    res.status(201).json(result.rows[0]);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// ===========================
//         MEMBER
// ===========================
app.get('/api/members', async (req, res) => {
  try {
    const result = await pool.query(
      `SELECT m.*, c.city_name
       FROM member m
       JOIN city c ON m.city_id = c.city_id
       ORDER BY m.member_id`
    );
    res.json(result.rows);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.get('/api/members/:id', async (req, res) => {
  try {
    const result = await pool.query(
      `SELECT m.*, c.city_name
       FROM member m
       JOIN city c ON m.city_id = c.city_id
       WHERE m.member_id=$1`,
      [req.params.id]
    );
    if (result.rows.length === 0) return res.status(404).json({ error: 'Member nahi mila' });
    res.json(result.rows[0]);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.post('/api/members', async (req, res) => {
  try {
    const { name, email, phone, date_of_birth, city_id } = req.body;
    const result = await pool.query(
      'INSERT INTO member (name, email, phone, date_of_birth, city_id) VALUES ($1,$2,$3,$4,$5) RETURNING *',
      [name, email, phone, date_of_birth, city_id]
    );
    res.status(201).json(result.rows[0]);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// ===========================
//      MEMBERSHIP_PLAN
// ===========================
app.get('/api/plans', async (req, res) => {
  try {
    const result = await pool.query(
      `SELECT mp.*, g.gym_name
       FROM membership_plan mp
       JOIN gym g ON mp.gym_id = g.gym_id
       ORDER BY mp.plan_id`
    );
    res.json(result.rows);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.post('/api/plans', async (req, res) => {
  try {
    const { plan_name, duration_days, price, gym_id } = req.body;
    const result = await pool.query(
      'INSERT INTO membership_plan (plan_name, duration_days, price, gym_id) VALUES ($1,$2,$3,$4) RETURNING *',
      [plan_name, duration_days, price, gym_id]
    );
    res.status(201).json(result.rows[0]);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// ===========================
//        ENROLLMENT
// ===========================
app.get('/api/enrollments', async (req, res) => {
  try {
    const result = await pool.query(
      `SELECT e.*, m.name AS member_name, mp.plan_name
       FROM enrollment e
       JOIN member m ON e.member_id = m.member_id
       JOIN membership_plan mp ON e.plan_id = mp.plan_id
       ORDER BY e.enrollment_id`
    );
    res.json(result.rows);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.post('/api/enrollments', async (req, res) => {
  try {
    const { member_id, plan_id, start_date, end_date, status } = req.body;
    const result = await pool.query(
      'INSERT INTO enrollment (member_id, plan_id, start_date, end_date, status) VALUES ($1,$2,$3,$4,$5) RETURNING *',
      [member_id, plan_id, start_date, end_date, status || 'active']
    );
    res.status(201).json(result.rows[0]);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// ===========================
//         PAYMENT
// ===========================
app.get('/api/payments', async (req, res) => {
  try {
    const result = await pool.query(
      `SELECT p.*, m.name AS member_name, mp.plan_name
       FROM payment p
       JOIN enrollment e ON p.enrollment_id = e.enrollment_id
       JOIN member m ON e.member_id = m.member_id
       JOIN membership_plan mp ON e.plan_id = mp.plan_id
       ORDER BY p.payment_id`
    );
    res.json(result.rows);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.post('/api/payments', async (req, res) => {
  try {
    const { enrollment_id, amount, payment_date, method } = req.body;
    const result = await pool.query(
      'INSERT INTO payment (enrollment_id, amount, payment_date, method) VALUES ($1,$2,$3,$4) RETURNING *',
      [enrollment_id, amount, payment_date, method]
    );
    res.status(201).json(result.rows[0]);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// ===========================
//         TRAINER
// ===========================
app.get('/api/trainers', async (req, res) => {
  try {
    const result = await pool.query(
      `SELECT t.*, g.gym_name
       FROM trainer t
       JOIN gym g ON t.gym_id = g.gym_id
       ORDER BY t.trainer_id`
    );
    res.json(result.rows);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.post('/api/trainers', async (req, res) => {
  try {
    const { name, specialization, gym_id } = req.body;
    const result = await pool.query(
      'INSERT INTO trainer (name, specialization, gym_id) VALUES ($1,$2,$3) RETURNING *',
      [name, specialization, gym_id]
    );
    res.status(201).json(result.rows[0]);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// ===========================
//          CLASS
// ===========================
app.get('/api/classes', async (req, res) => {
  try {
    const result = await pool.query(
      `SELECT cl.*, t.name AS trainer_name, g.gym_name
       FROM class cl
       JOIN trainer t ON cl.trainer_id = t.trainer_id
       JOIN gym g ON cl.gym_id = g.gym_id
       ORDER BY cl.class_id`
    );
    res.json(result.rows);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.post('/api/classes', async (req, res) => {
  try {
    const { class_name, trainer_id, gym_id, schedule_day, start_time, capacity } = req.body;
    const result = await pool.query(
      'INSERT INTO class (class_name, trainer_id, gym_id, schedule_day, start_time, capacity) VALUES ($1,$2,$3,$4,$5,$6) RETURNING *',
      [class_name, trainer_id, gym_id, schedule_day, start_time, capacity]
    );
    res.status(201).json(result.rows[0]);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// ===========================
//       CLASS_BOOKING
// ===========================
app.get('/api/bookings', async (req, res) => {
  try {
    const result = await pool.query(
      `SELECT cb.*, m.name AS member_name, cl.class_name
       FROM class_booking cb
       JOIN member m ON cb.member_id = m.member_id
       JOIN class cl ON cb.class_id = cl.class_id
       ORDER BY cb.booking_id`
    );
    res.json(result.rows);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.post('/api/bookings', async (req, res) => {
  try {
    const { member_id, class_id, booking_date, status } = req.body;
    const result = await pool.query(
      'INSERT INTO class_booking (member_id, class_id, booking_date, status) VALUES ($1,$2,$3,$4) RETURNING *',
      [member_id, class_id, booking_date, status || 'confirmed']
    );
    res.status(201).json(result.rows[0]);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// ===========================
//        ATTENDANCE
// ===========================
app.get('/api/attendance', async (req, res) => {
  try {
    const result = await pool.query(
      `SELECT a.*, m.name AS member_name, g.gym_name
       FROM attendance a
       JOIN member m ON a.member_id = m.member_id
       JOIN gym g ON a.gym_id = g.gym_id
       ORDER BY a.check_in DESC`
    );
    res.json(result.rows);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.post('/api/attendance', async (req, res) => {
  try {
    const { member_id, gym_id } = req.body;
    const result = await pool.query(
      'INSERT INTO attendance (member_id, gym_id, check_in) VALUES ($1,$2,NOW()) RETURNING *',
      [member_id, gym_id]
    );
    res.status(201).json(result.rows[0]);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// ===========================
//        EQUIPMENT
// ===========================
app.ge t('/api/equipment', async (req, res) => {
  try {
    const result = await pool.query(
      `SELECT e.*, g.gym_name
       FROM equipment e
       JOIN gym g ON e.gym_id = g.gym_id
       ORDER BY e.equipment_id`
    );
    res.json(result.rows);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.post('/api/equipment', async (req, res) => {
  try {
    const { equipment_name, category, gym_id } = req.body;
    const result = await pool.query(
      'INSERT INTO equipment (equipment_name, category, gym_id) VALUES ($1,$2,$3) RETURNING *',
      [equipment_name, category, gym_id]
    );
    res.status(201).json(result.rows[0]);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// ===========================
//   EQUIPMENT_MAINTENANCE
// ===========================
app.get('/api/maintenance', async (req, res) => {
  try {
    const result = await pool.query(
      `SELECT em.*, e.equipment_name, g.gym_name
       FROM equipment_maintenance em
       JOIN equipment e ON em.equipment_id = e.equipment_id
       JOIN gym g ON e.gym_id = g.gym_id
       ORDER BY em.maintenance_date DESC`
    );
    res.json(result.rows);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.post('/api/maintenance', async (req, res) => {
  try {
    const { equipment_id, maintenance_date, description, status } = req.body;
    const result = await pool.query(
      'INSERT INTO equipment_maintenance (equipment_id, maintenance_date, description, status) VALUES ($1,$2,$3,$4) RETURNING *',
      [equipment_id, maintenance_date, description, status || 'pending']
    );
    res.status(201).json(result.rows[0]);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// ===========================
//          STAFF
// ===========================
app.get('/api/staff', async (req, res) => {
  try {
    const result = await pool.query(
      `SELECT s.*, g.gym_name
       FROM staff s
       JOIN gym g ON s.gym_id = g.gym_id
       ORDER BY s.staff_id`
    );
    res.json(result.rows);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.post('/api/staff', async (req, res) => {
  try {
    const { name, role, gym_id } = req.body;
    const result = await pool.query(
      'INSERT INTO staff (name, role, gym_id) VALUES ($1,$2,$3) RETURNING *',
      [name, role, gym_id]
    );
    res.status(201).json(result.rows[0]);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// ===========================
//          LOCKER
// ===========================
app.get('/api/lockers', async (req, res) => {
  try {
    const result = await pool.query(
      `SELECT l.*, g.gym_name
       FROM locker l
       JOIN gym g ON l.gym_id = g.gym_id
       ORDER BY l.locker_id`
    );
    res.json(result.rows);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.post('/api/lockers', async (req, res) => {
  try {
    const { locker_number, gym_id } = req.body;
    const result = await pool.query(
      'INSERT INTO locker (locker_number, gym_id) VALUES ($1,$2) RETURNING *',
      [locker_number, gym_id]
    );
    res.status(201).json(result.rows[0]);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// ===========================
//      LOCKER_ASSIGNMENT
// ===========================
app.get('/api/locker-assignments', async (req, res) => {
  try {
    const result = await pool.query(
      `SELECT la.*, m.name AS member_name, l.locker_number, g.gym_name
       FROM locker_assignment la
       JOIN member m ON la.member_id = m.member_id
       JOIN locker l ON la.locker_id = l.locker_id
       JOIN gym g ON l.gym_id = g.gym_id
       ORDER BY la.assignment_id`
    );
    res.json(result.rows);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.post('/api/locker-assignments', async (req, res) => {
  try {
    const { locker_id, member_id, assigned_date, release_date } = req.body;
    const result = await pool.query(
      'INSERT INTO locker_assignment (locker_id, member_id, assigned_date, release_date) VALUES ($1,$2,$3,$4) RETURNING *',
      [locker_id, member_id, assigned_date, release_date || null]
    );
    res.status(201).json(result.rows[0]);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// ===========================
//        SERVER START
// ===========================
app.listen(process.env.PORT, () => {
  console.log(`Server running on port ${process.env.PORT}`);
});

*schema.sql #code
CREATE TABLE IF NOT EXISTS city (
  city_id SERIAL PRIMARY KEY,
  city_name VARCHAR(100),
  country VARCHAR(100)
);

CREATE TABLE IF NOT EXISTS gym (
  gym_id SERIAL PRIMARY KEY,
  gym_name VARCHAR(100),
  address TEXT,
  city_id INT REFERENCES city(city_id)
);

CREATE TABLE IF NOT EXISTS member (
  member_id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  email VARCHAR(100) UNIQUE,
  phone VARCHAR(20),
  date_of_birth DATE,
  city_id INT REFERENCES city(city_id)
);

CREATE TABLE IF NOT EXISTS membership_plan (
  plan_id SERIAL PRIMARY KEY,
  plan_name VARCHAR(100),
  duration_days INT,
  price NUMERIC,
  gym_id INT REFERENCES gym(gym_id)
);

CREATE TABLE IF NOT EXISTS enrollment (
  enrollment_id SERIAL PRIMARY KEY,
  member_id INT REFERENCES member(member_id),
  plan_id INT REFERENCES membership_plan(plan_id),
  start_date DATE,
  end_date DATE,
  status VARCHAR(20) DEFAULT 'active'
);

CREATE TABLE IF NOT EXISTS payment (
  payment_id SERIAL PRIMARY KEY,
  enrollment_id INT REFERENCES enrollment(enrollment_id),
  amount NUMERIC,
  payment_date DATE,
  method VARCHAR(50)
);

CREATE TABLE IF NOT EXISTS trainer (
  trainer_id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  specialization VARCHAR(100),
  gym_id INT REFERENCES gym(gym_id)
);

CREATE TABLE IF NOT EXISTS class (
  class_id SERIAL PRIMARY KEY,
  class_name VARCHAR(100),
  trainer_id INT REFERENCES trainer(trainer_id),
  gym_id INT REFERENCES gym(gym_id),
  schedule_day VARCHAR(20),
  start_time TIME,
  capacity INT
);

CREATE TABLE IF NOT EXISTS class_booking (
  booking_id SERIAL PRIMARY KEY,
  member_id INT REFERENCES member(member_id),
  class_id INT REFERENCES class(class_id),
  booking_date DATE,
  status VARCHAR(20) DEFAULT 'confirmed'
);

CREATE TABLE IF NOT EXISTS attendance (
  attendance_id SERIAL PRIMARY KEY,
  member_id INT REFERENCES member(member_id),
  gym_id INT REFERENCES gym(gym_id),
  check_in TIMESTAMP DEFAULT NOW(),
  check_out TIMESTAMP
);

CREATE TABLE IF NOT EXISTS equipment (
  equipment_id SERIAL PRIMARY KEY,
  equipment_name VARCHAR(100),
  category VARCHAR(100),
  gym_id INT REFERENCES gym(gym_id)
);

CREATE TABLE IF NOT EXISTS equipment_maintenance (
  maintenance_id SERIAL PRIMARY KEY,
  equipment_id INT REFERENCES equipment(equipment_id),
  maintenance_date DATE,
  description TEXT,
  status VARCHAR(20) DEFAULT 'pending'
);

CREATE TABLE IF NOT EXISTS staff (
  staff_id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  role VARCHAR(50),
  gym_id INT REFERENCES gym(gym_id)
);

CREATE TABLE IF NOT EXISTS locker (
  locker_id SERIAL PRIMARY KEY,
  locker_number INT UNIQUE,
  gym_id INT REFERENCES gym(gym_id)
);

CREATE TABLE IF NOT EXISTS locker_assignment (
  assignment_id SERIAL PRIMARY KEY,
  locker_id INT REFERENCES locker(locker_id),
  member_id INT REFERENCES member(member_id),
  assigned_date DATE,
  release_date DATE
);

-- 1. CITY
INSERT INTO city (city_id, city_name, country) VALUES
(1, 'Karachi',    'Pakistan'),
(2, 'Lahore',     'Pakistan'),
(3, 'Islamabad',  'Pakistan'),
(4, 'Rawalpindi', 'Pakistan'),
(5, 'Faisalabad', 'Pakistan')
ON CONFLICT (city_id) DO NOTHING;

-- 2. GYM
INSERT INTO gym (gym_id, gym_name, address, city_id) VALUES
(1, 'FitZone Gym',      'Block 5, Clifton, Karachi',  1),
(2, 'PowerHouse Gym',   'Gulberg III, Lahore',         2),
(3, 'IronCore Fitness', 'F-7 Markaz, Islamabad',      3),
(4, 'StrongBody Gym',   'Saddar, Rawalpindi',          4)
ON CONFLICT (gym_id) DO NOTHING;

-- 3. MEMBERSHIP_PLAN
INSERT INTO membership_plan (plan_id, plan_name, duration_days, price, gym_id) VALUES
(1, 'Monthly',   30,  3000.00, 1),
(2, 'Quarterly', 90,  8000.00, 1),
(3, 'Yearly',   365, 28000.00, 1),
(4, 'Monthly',   30,  3500.00, 2),
(5, 'Quarterly', 90,  9000.00, 2),
(6, 'Monthly',   30,  2800.00, 3)
ON CONFLICT (plan_id) DO NOTHING;

-- 4. TRAINER
INSERT INTO trainer (trainer_id, name, specialization, gym_id) VALUES
(1, 'Ahmed Raza',   'Weight Training',   1),
(2, 'Nadia Ali',    'Yoga & Zumba',      1),
(3, 'Bilal Khan',   'CrossFit',          2),
(4, 'Sana Malik',   'Cardio & Aerobics', 2),
(5, 'Usman Tariq',  'Powerlifting',      3),
(6, 'Hina Qureshi', 'Pilates',           3)
ON CONFLICT (trainer_id) DO NOTHING;

-- 5. STAFF
INSERT INTO staff (staff_id, name, role, gym_id) VALUES
(1, 'Kamran Iqbal',  'Manager',      1),
(2, 'Farrukh Baig',  'Receptionist', 1),
(3, 'Zara Hussain',  'Receptionist', 1),
(4, 'Naveed Akhtar', 'Manager',      2),
(5, 'Rabia Saleem',  'Receptionist', 2),
(6, 'Tariq Mehmood', 'Manager',      3),
(7, 'Ayesha Noor',   'Receptionist', 3),
(8, 'Salman Butt',   'Receptionist', 4)
ON CONFLICT (staff_id) DO NOTHING;

-- 6. MEMBER
INSERT INTO member (member_id, name, email, phone, date_of_birth, city_id) VALUES
(1,  'Ali Hassan',     'ali.hassan@gmail.com',    '0300-1111001', '1995-03-15', 1),
(2,  'Sara Khan',      'sara.khan@gmail.com',     '0311-2222002', '1998-07-22', 1),
(3,  'Umar Farooq',    'umar.farooq@gmail.com',   '0321-3333003', '1993-11-05', 1),
(4,  'Mehwish Zafar',  'mehwish.z@gmail.com',     '0333-4444004', '1997-01-30', 1),
(5,  'Adeel Siddiqui', 'adeel.sid@gmail.com',     '0345-5555005', '1990-09-18', 1),
(6,  'Fatima Iqbal',   'fatima.iq@gmail.com',     '0300-6666006', '1996-04-12', 2),
(7,  'Hassan Mirza',   'hassan.m@gmail.com',      '0311-7777007', '1994-08-25', 2),
(8,  'Noor Ul Ain',    'noor.ain@gmail.com',      '0321-8888008', '1999-02-14', 2),
(9,  'Shahzad Ahmed',  'shahzad.a@gmail.com',     '0333-9999009', '1991-06-03', 2),
(10, 'Rabia Nasir',    'rabia.n@gmail.com',       '0345-1010010', '1997-12-20', 2),
(11, 'Bilal Chaudhry', 'bilal.ch@gmail.com',      '0300-1111011', '1992-05-08', 3),
(12, 'Amna Sheikh',    'amna.sh@gmail.com',       '0311-1212012', '1998-10-17', 3),
(13, 'Zaid Hamid',     'zaid.h@gmail.com',        '0321-1313013', '1995-07-29', 3),
(14, 'Sobia Arshad',   'sobia.ar@gmail.com',      '0333-1414014', '1993-03-11', 3),
(15, 'Imran Qureshi',  'imran.q@gmail.com',       '0345-1515015', '1989-11-24', 3),
(16, 'Mahnoor Javed',  'mahnoor.j@gmail.com',     '0300-1616016', '2000-01-05', 4),
(17, 'Faisal Rehman',  'faisal.r@gmail.com',      '0311-1717017', '1996-09-13', 4),
(18, 'Hira Baig',      'hira.b@gmail.com',        '0321-1818018', '1994-06-27', 4),
(19, 'Saad Mahmood',   'saad.m@gmail.com',        '0333-1919019', '1991-04-02', 4),
(20, 'Zainab Younis',  'zainab.y@gmail.com',      '0345-2020020', '1999-08-16', 1)
ON CONFLICT (member_id) DO NOTHING;

-- 7. ENROLLMENT
INSERT INTO enrollment (enrollment_id, member_id, plan_id, start_date, end_date, status) VALUES
(1,  1,  1, '2026-01-01', '2026-01-31', 'expired'),
(2,  2,  2, '2026-02-01', '2026-04-30', 'expired'),
(3,  3,  3, '2025-06-01', '2026-05-31', 'active'),
(4,  4,  1, '2026-04-01', '2026-04-30', 'expired'),
(5,  5,  2, '2026-03-01', '2026-05-31', 'active'),
(6,  6,  4, '2026-01-15', '2026-02-14', 'expired'),
(7,  7,  5, '2026-02-01', '2026-04-30', 'expired'),
(8,  8,  4, '2026-04-01', '2026-04-30', 'expired'),
(9,  9,  5, '2026-03-01', '2026-05-31', 'active'),
(10, 10, 4, '2026-05-01', '2026-05-31', 'active'),
(11, 11, 6, '2026-01-01', '2026-01-31', 'expired'),
(12, 12, 6, '2026-03-01', '2026-03-31', 'expired'),
(13, 13, 6, '2026-04-01', '2026-04-30', 'expired'),
(14, 14, 6, '2026-05-01', '2026-05-31', 'active'),
(15, 15, 3, '2025-08-01', '2026-07-31', 'active'),
(16, 16, 1, '2026-05-01', '2026-05-31', 'active'),
(17, 17, 2, '2026-04-01', '2026-06-30', 'active'),
(18, 18, 1, '2026-05-01', '2026-05-31', 'active'),
(19, 19, 2, '2026-03-01', '2026-05-31', 'active'),
(20, 20, 1, '2026-05-01', '2026-05-31', 'active')
ON CONFLICT (enrollment_id) DO NOTHING;

-- 8. PAYMENT
INSERT INTO payment (payment_id, enrollment_id, amount, payment_date, method) VALUES
(1,  1,   3000.00, '2026-01-01', 'Cash'),
(2,  2,   8000.00, '2026-02-01', 'Card'),
(3,  3,  28000.00, '2025-06-01', 'Bank Transfer'),
(4,  4,   3000.00, '2026-04-01', 'Cash'),
(5,  5,   8000.00, '2026-03-01', 'Card'),
(6,  6,   3500.00, '2026-01-15', 'Cash'),
(7,  7,   9000.00, '2026-02-01', 'Card'),
(8,  8,   3500.00, '2026-04-01', 'Cash'),
(9,  9,   9000.00, '2026-03-01', 'Bank Transfer'),
(10, 10,  3500.00, '2026-05-01', 'Card'),
(11, 11,  2800.00, '2026-01-01', 'Cash'),
(12, 12,  2800.00, '2026-03-01', 'Card'),
(13, 13,  2800.00, '2026-04-01', 'Cash'),
(14, 14,  2800.00, '2026-05-01', 'Card'),
(15, 15, 28000.00, '2025-08-01', 'Bank Transfer'),
(16, 16,  3000.00, '2026-05-01', 'Cash'),
(17, 17,  8000.00, '2026-04-01', 'Card'),
(18, 18,  3000.00, '2026-05-01', 'Cash'),
(19, 19,  8000.00, '2026-03-01', 'Card'),
(20, 20,  3000.00, '2026-05-01', 'Cash')
ON CONFLICT (payment_id) DO NOTHING;

-- 9. CLASS
INSERT INTO class (class_id, class_name, trainer_id, gym_id, schedule_day, start_time, capacity) VALUES
(1, 'Weight Training', 1, 1, 'Monday',    '07:00:00', 20),
(2, 'Yoga',            2, 1, 'Wednesday', '08:00:00', 15),
(3, 'Zumba',           2, 1, 'Friday',    '06:00:00', 25),
(4, 'CrossFit',        3, 2, 'Tuesday',   '07:30:00', 18),
(5, 'Cardio Blast',    4, 2, 'Thursday',  '06:30:00', 20),
(6, 'Powerlifting',    5, 3, 'Monday',    '09:00:00', 12),
(7, 'Pilates',         6, 3, 'Wednesday', '10:00:00', 15),
(8, 'HIIT',            3, 2, 'Saturday',  '08:00:00', 20)
ON CONFLICT (class_id) DO NOTHING;

-- 10. CLASS_BOOKING
INSERT INTO class_booking (booking_id, member_id, class_id, booking_date, status) VALUES
(1,  1,  1, '2026-05-05', 'confirmed'),
(2,  2,  2, '2026-05-07', 'confirmed'),
(3,  3,  1, '2026-05-05', 'confirmed'),
(4,  4,  3, '2026-05-09', 'cancelled'),
(5,  5,  1, '2026-05-12', 'confirmed'),
(6,  6,  4, '2026-05-06', 'confirmed'),
(7,  7,  5, '2026-05-08', 'confirmed'),
(8,  8,  4, '2026-05-06', 'confirmed'),
(9,  9,  8, '2026-05-10', 'confirmed'),
(10, 10, 5, '2026-05-08', 'cancelled'),
(11, 11, 6, '2026-05-05', 'confirmed'),
(12, 12, 7, '2026-05-07', 'confirmed'),
(13, 13, 6, '2026-05-12', 'confirmed'),
(14, 14, 7, '2026-05-14', 'confirmed'),
(15, 15, 6, '2026-05-19', 'confirmed'),
(16, 16, 1, '2026-05-05', 'cancelled'),
(17, 17, 5, '2026-05-08', 'confirmed'),
(18, 18, 2, '2026-05-07', 'confirmed'),
(19, 19, 8, '2026-05-10', 'confirmed'),
(20, 20, 3, '2026-05-09', 'confirmed')
ON CONFLICT (booking_id) DO NOTHING;

-- 11. ATTENDANCE
INSERT INTO attendance (attendance_id, member_id, gym_id, check_in, check_out) VALUES
(1,  1,  1, '2026-05-05 07:00:00', '2026-05-05 08:30:00'),
(2,  2,  1, '2026-05-07 08:00:00', '2026-05-07 09:15:00'),
(3,  3,  1, '2026-05-05 07:05:00', '2026-05-05 08:45:00'),
(4,  4,  1, '2026-05-09 06:00:00', '2026-05-09 07:30:00'),
(5,  5,  1, '2026-05-12 07:00:00', '2026-05-12 08:30:00'),
(6,  6,  2, '2026-05-06 07:30:00', '2026-05-06 09:00:00'),
(7,  7,  2, '2026-05-08 06:30:00', '2026-05-08 08:00:00'),
(8,  8,  2, '2026-05-06 07:35:00', '2026-05-06 09:05:00'),
(9,  9,  2, '2026-05-10 08:00:00', '2026-05-10 09:30:00'),
(10, 10, 2, '2026-05-08 06:30:00', '2026-05-08 07:45:00'),
(11, 11, 3, '2026-05-05 09:00:00', '2026-05-05 10:30:00'),
(12, 12, 3, '2026-05-07 10:00:00', '2026-05-07 11:15:00'),
(13, 13, 3, '2026-05-12 09:05:00', '2026-05-12 10:45:00'),
(14, 14, 3, '2026-05-14 10:00:00', '2026-05-14 11:30:00'),
(15, 15, 3, '2026-05-19 09:00:00', '2026-05-19 10:30:00'),
(16, 16, 1, '2026-05-05 07:10:00', '2026-05-05 08:20:00'),
(17, 17, 2, '2026-05-08 06:35:00', '2026-05-08 08:10:00'),
(18, 18, 1, '2026-05-07 08:05:00', '2026-05-07 09:20:00'),
(19, 19, 2, '2026-05-10 08:10:00', '2026-05-10 09:40:00'),
(20, 20, 1, '2026-05-09 06:00:00', '2026-05-09 07:20:00')
ON CONFLICT (attendance_id) DO NOTHING;

-- 12. EQUIPMENT
INSERT INTO equipment (equipment_id, equipment_name, category, gym_id) VALUES
(1,  'Treadmill',          'Cardio',    1),
(2,  'Rowing Machine',     'Cardio',    1),
(3,  'Bench Press',        'Strength',  1),
(4,  'Dumbbells Set',      'Strength',  2),
(5,  'Leg Press Machine',  'Strength',  2),
(6,  'Stationary Bike',    'Cardio',    2),
(7,  'Pull-Up Bar',        'Strength',  3),
(8,  'Kettlebells Set',    'Strength',  3),
(9,  'Elliptical Trainer', 'Cardio',    3),
(10, 'Cable Machine',      'Strength',  4)
ON CONFLICT (equipment_id) DO NOTHING;

-- 13. EQUIPMENT_MAINTENANCE
INSERT INTO equipment_maintenance (maintenance_id, equipment_id, maintenance_date, description, status) VALUES
(1,  1,  '2026-03-10', 'Belt replacement',            'completed'),
(2,  2,  '2026-02-20', 'Chain lubrication',           'completed'),
(3,  3,  '2026-04-05', 'Spring and cable check',      'completed'),
(4,  4,  '2026-01-15', 'Rubber grip replacement',     'completed'),
(5,  5,  '2026-03-22', 'Weight pin repair',           'completed'),
(6,  6,  '2026-04-18', 'Pedal bearing replacement',   'completed'),
(7,  7,  '2026-02-10', 'Bolt tightening',             'completed'),
(8,  8,  '2026-05-01', 'Surface coating',             'pending'),
(9,  9,  '2026-04-28', 'Foot pedal adjustment',       'completed'),
(10, 10, '2026-05-10', 'Cable and pulley inspection', 'pending')
ON CONFLICT (maintenance_id) DO NOTHING;

-- 14. LOCKER
INSERT INTO locker (locker_id, locker_number, gym_id) VALUES
(1,  'L-101', 1), (2,  'L-102', 1), (3,  'L-103', 1), (4,  'L-104', 1), (5,  'L-105', 1),
(6,  'L-201', 2), (7,  'L-202', 2), (8,  'L-203', 2), (9,  'L-204', 2), (10, 'L-205', 2),
(11, 'L-301', 3), (12, 'L-302', 3), (13, 'L-303', 3), (14, 'L-304', 3), (15, 'L-305', 3),
(16, 'L-401', 4), (17, 'L-402', 4), (18, 'L-403', 4), (19, 'L-404', 4), (20, 'L-405', 4)
ON CONFLICT (locker_id) DO NOTHING;

-- 15. LOCKER_ASSIGNMENT
INSERT INTO locker_assignment (assignment_id, locker_id, member_id, assigned_date, release_date) VALUES
(1,  1,  1,  '2026-01-01', '2026-01-31'),
(2,  2,  2,  '2026-02-01', '2026-04-30'),
(3,  3,  3,  '2025-06-01', NULL),
(4,  4,  4,  '2026-04-01', '2026-04-30'),
(5,  5,  5,  '2026-03-01', NULL),
(6,  6,  6,  '2026-01-15', '2026-02-14'),
(7,  7,  7,  '2026-02-01', '2026-04-30'),
(8,  8,  8,  '2026-04-01', '2026-04-30'),
(9,  9,  9,  '2026-03-01', NULL),
(10, 10, 10, '2026-05-01', NULL),
(11, 11, 11, '2026-01-01', '2026-01-31'),
(12, 12, 12, '2026-03-01', '2026-03-31'),
(13, 13, 13, '2026-04-01', '2026-04-30'),
(14, 14, 14, '2026-05-01', NULL),
(15, 15, 15, '2025-08-01', NULL),
(16, 16, 16, '2026-05-01', NULL),
(17, 17, 17, '2026-04-01', NULL),
(18, 18, 18, '2026-05-01', NULL),
(19, 19, 19, '2026-03-01', NULL),
(20, 20, 20, '2026-05-01', NULL)
ON CONFLICT (assignment_id) DO NOTHING;

-- Sequence reset (agar AUTO_INCREMENT aage se sahi kaam kare)
SELECT setval('city_city_id_seq',              (SELECT MAX(city_id)         FROM city));
SELECT setval('gym_gym_id_seq',                (SELECT MAX(gym_id)          FROM gym));
SELECT setval('member_member_id_seq',          (SELECT MAX(member_id)       FROM member));
SELECT setval('membership_plan_plan_id_seq',   (SELECT MAX(plan_id)         FROM membership_plan));
SELECT setval('enrollment_enrollment_id_seq',  (SELECT MAX(enrollment_id)   FROM enrollment));
SELECT setval('payment_payment_id_seq',        (SELECT MAX(payment_id)      FROM payment));
SELECT setval('trainer_trainer_id_seq',        (SELECT MAX(trainer_id)      FROM trainer));
SELECT setval('class_class_id_seq',            (SELECT MAX(class_id)        FROM class));
SELECT setval('class_booking_booking_id_seq',  (SELECT MAX(booking_id)      FROM class_booking));
SELECT setval('attendance_attendance_id_seq',  (SELECT MAX(attendance_id)   FROM attendance));
SELECT setval('equipment_equipment_id_seq',    (SELECT MAX(equipment_id)    FROM equipment));
SELECT setval('equipment_maintenance_maintenance_id_seq', (SELECT MAX(maintenance_id) FROM equipment_maintenance));
SELECT setval('staff_staff_id_seq',            (SELECT MAX(staff_id)        FROM staff));
SELECT setval('locker_locker_id_seq',          (SELECT MAX(locker_id)       FROM locker));
SELECT setval('locker_assignment_assignment_id_seq', (SELECT MAX(assignment_id) FROM locker_assignment));


*db.js #code
const { Pool } = require('pg');
require('dotenv').config();

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  ssl: { rejectUnauthorized: false }
});

module.exports = pool;

* .env file

DATABASE_URL=postgresql://neondb_owner:npg_ypSmUIBsKN29@ep-odd-dust-apoij3du-pooler.c-7.us-east-1.aws.neon.tech/neondb?sslmode=require&channel_binding=require
PORT=3000

$fontend *index.html #code:
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>GymPro — Management System</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <aside class="sidebar">
    <div class="sidebar-logo">
      <div class="logo-icon">G</div>
      <div>
        <div class="logo-title">GymPro</div>
        <div class="logo-sub">Management System</div>
      </div>
    </div>

    <div class="sidebar-section-label">MAIN MENU</div>
    <nav class="sidebar-nav">
      <button class="nav-btn active" onclick="showSection('dashboard', this)">
        <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/></svg>
        Dashboard
      </button>
      <button class="nav-btn" onclick="showSection('members', this)">
        <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
        Members
      </button>
      <button class="nav-btn" onclick="showSection('trainers', this)">
        <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><circle cx="12" cy="8" r="4"/><path d="M6 20v-2a4 4 0 0 1 4-4h4a4 4 0 0 1 4 4v2"/></svg>
        Trainers
      </button>
      <button class="nav-btn" onclick="showSection('gyms', this)">
        <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></svg>
        Gyms
      </button>
    </nav>

    <div class="sidebar-section-label">MANAGEMENT</div>
    <nav class="sidebar-nav">
      <button class="nav-btn" onclick="showSection('plans', this)">
        <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/></svg>
        Plans
      </button>
      <button class="nav-btn" onclick="showSection('enrollments', this)">
        <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M16 4h2a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h2"/><rect x="8" y="2" width="8" height="4" rx="1" ry="1"/></svg>
        Enrollments
      </button>
      <button class="nav-btn" onclick="showSection('payments', this)">
        <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect x="1" y="4" width="22" height="16" rx="2" ry="2"/><line x1="1" y1="10" x2="23" y2="10"/></svg>
        Payments
      </button>
      <button class="nav-btn" onclick="showSection('attendance', this)">
        <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><polyline points="9 11 12 14 22 4"/><path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"/></svg>
        Attendance
      </button>
    </nav>

    <div class="sidebar-section-label">FACILITIES</div>
    <nav class="sidebar-nav">
      <button class="nav-btn" onclick="showSection('classes', this)">
        <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="18" rx="2" ry="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
        Classes
      </button>
      <button class="nav-btn" onclick="showSection('bookings', this)">
        <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M20 12V22H4V12"/><path d="M22 7H2v5h20V7z"/><path d="M12 22V7"/><path d="M12 7H7.5a2.5 2.5 0 0 1 0-5C11 2 12 7 12 7z"/><path d="M12 7h4.5a2.5 2.5 0 0 0 0-5C13 2 12 7 12 7z"/></svg>
        Bookings
      </button>
      <button class="nav-btn" onclick="showSection('equipment', this)">
        <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"/><path d="M12 1v4M12 19v4M4.22 4.22l2.83 2.83M16.95 16.95l2.83 2.83M1 12h4M19 12h4M4.22 19.78l2.83-2.83M16.95 7.05l2.83-2.83"/></svg>
        Equipment
      </button>
      <button class="nav-btn" onclick="showSection('maintenance', this)">
        <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/></svg>
        Maintenance
      </button>
      <button class="nav-btn" onclick="showSection('staff', this)">
        <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
        Staff
      </button>
      <button class="nav-btn" onclick="showSection('lockers', this)">
        <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect x="3" y="11" width="18" height="11" rx="2" ry="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>
        Lockers
      </button>
      <button class="nav-btn" onclick="showSection('locker-assignments', this)">
        <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M21 2l-2 2m-7.61 7.61a5.5 5.5 0 1 1-7.778 7.778 5.5 5.5 0 0 1 7.777-7.777zm0 0L15.5 7.5m0 0l3 3L22 7l-3-3m-3.5 3.5L19 4"/></svg>
        Locker Assign
      </button>
    </nav>
  </aside>

  <div class="main">
    <header class="topbar">
      <div class="topbar-title" id="page-title">Dashboard</div>
      <div class="topbar-right">
        <div class="topbar-badge">Admin</div>
      </div>
    </header>

    <!-- DASHBOARD -->
    <div id="dashboard" class="section active">
      <div class="stat-grid">
        <div class="stat-card" style="border-top:3px solid #6366f1" onclick="showSectionByName('members')">
          <div class="stat-label">Total Members</div>
          <div class="stat-value" id="total-members">—</div>
          <div class="stat-desc">Click to view members</div>
        </div>
        <div class="stat-card" style="border-top:3px solid #0ea5e9" onclick="showSectionByName('trainers')">
          <div class="stat-label">Trainers</div>
          <div class="stat-value" id="total-trainers">—</div>
          <div class="stat-desc">Click to view trainers</div>
        </div>
        <div class="stat-card" style="border-top:3px solid #10b981" onclick="showSectionByName('gyms')">
          <div class="stat-label">Gyms</div>
          <div class="stat-value" id="total-gyms">—</div>
          <div class="stat-desc">Click to view gyms</div>
        </div>
        <div class="stat-card" style="border-top:3px solid #f59e0b" onclick="showSectionByName('payments')">
          <div class="stat-label">Payments</div>
          <div class="stat-value" id="total-payments">—</div>
          <div class="stat-desc">Click to view payments</div>
        </div>
        <div class="stat-card" style="border-top:3px solid #ef4444" onclick="showSectionByName('classes')">
          <div class="stat-label">Classes</div>
          <div class="stat-value" id="total-classes">—</div>
          <div class="stat-desc">Click to view classes</div>
        </div>
        <div class="stat-card" style="border-top:3px solid #8b5cf6" onclick="showSectionByName('staff')">
          <div class="stat-label">Staff</div>
          <div class="stat-value" id="total-staff">—</div>
          <div class="stat-desc">Click to view staff</div>
        </div>
      </div>
    </div>

    <!-- MEMBERS -->
    <div id="members" class="section">
      <div class="section-header">
        <div><div class="section-title">Members</div><div class="section-sub">All registered gym members</div></div>
      </div>
      <div class="table-card">
        <table>
          <thead><tr><th>ID</th><th>Name</th><th>Email</th><th>Phone</th><th>City</th></tr></thead>
          <tbody id="members-body"></tbody>
        </table>
      </div>
    </div>

    <!-- TRAINERS -->
    <div id="trainers" class="section">
      <div class="section-header">
        <div><div class="section-title">Trainers</div><div class="section-sub">All gym trainers</div></div>
      </div>
      <div class="table-card">
        <table>
          <thead><tr><th>ID</th><th>Name</th><th>Specialization</th><th>Gym</th></tr></thead>
          <tbody id="trainers-body"></tbody>
        </table>
      </div>
    </div>

    <!-- GYMS -->
    <div id="gyms" class="section">
      <div class="section-header">
        <div><div class="section-title">Gyms</div><div class="section-sub">All gym branches</div></div>
      </div>
      <div class="table-card">
        <table>
          <thead><tr><th>ID</th><th>Gym Name</th><th>Address</th><th>City</th></tr></thead>
          <tbody id="gyms-body"></tbody>
        </table>
      </div>
    </div>

    <!-- PLANS -->
    <div id="plans" class="section">
      <div class="section-header">
        <div><div class="section-title">Membership Plans</div><div class="section-sub">All subscription plans</div></div>
      </div>
      <div class="table-card">
        <table>
          <thead><tr><th>ID</th><th>Plan Name</th><th>Duration</th><th>Price</th><th>Gym</th></tr></thead>
          <tbody id="plans-body"></tbody>
        </table>
      </div>
    </div>

    <!-- ENROLLMENTS -->
    <div id="enrollments" class="section">
      <div class="section-header">
        <div><div class="section-title">Enrollments</div><div class="section-sub">Member plan enrollments</div></div>
      </div>
      <div class="table-card">
        <table>
          <thead><tr><th>ID</th><th>Member</th><th>Plan</th><th>Start</th><th>End</th><th>Status</th></tr></thead>
          <tbody id="enrollments-body"></tbody>
        </table>
      </div>
    </div>

    <!-- PAYMENTS -->
    <div id="payments" class="section">
      <div class="section-header">
        <div><div class="section-title">Payments</div><div class="section-sub">All payment transactions</div></div>
      </div>
      <div class="table-card">
        <table>
          <thead><tr><th>ID</th><th>Member</th><th>Plan</th><th>Amount</th><th>Method</th></tr></thead>
          <tbody id="payments-body"></tbody>
        </table>
      </div>
    </div>

    <!-- CLASSES -->
    <div id="classes" class="section">
      <div class="section-header">
        <div><div class="section-title">Classes</div><div class="section-sub">All fitness classes</div></div>
      </div>
      <div class="table-card">
        <table>
          <thead><tr><th>ID</th><th>Class</th><th>Trainer</th><th>Gym</th><th>Day</th><th>Time</th><th>Capacity</th></tr></thead>
          <tbody id="classes-body"></tbody>
        </table>
      </div>
    </div>

    <!-- BOOKINGS -->
    <div id="bookings" class="section">
      <div class="section-header">
        <div><div class="section-title">Bookings</div><div class="section-sub">All class bookings</div></div>
      </div>
      <div class="table-card">
        <table>
          <thead><tr><th>ID</th><th>Member</th><th>Class</th><th>Date</th><th>Status</th></tr></thead>
          <tbody id="bookings-body"></tbody>
        </table>
      </div>
    </div>

    <!-- ATTENDANCE -->
    <div id="attendance" class="section">
      <div class="section-header">
        <div><div class="section-title">Attendance</div><div class="section-sub">Member check-in records</div></div>
      </div>
      <div class="table-card">
        <table>
          <thead><tr><th>ID</th><th>Member</th><th>Gym</th><th>Check In</th></tr></thead>
          <tbody id="attendance-body"></tbody>
        </table>
      </div>
    </div>

    <!-- EQUIPMENT -->
    <div id="equipment" class="section">
      <div class="section-header">
        <div><div class="section-title">Equipment</div><div class="section-sub">All gym equipment</div></div>
      </div>
      <div class="table-card">
        <table>
          <thead><tr><th>ID</th><th>Name</th><th>Category</th><th>Gym</th></tr></thead>
          <tbody id="equipment-body"></tbody>
        </table>
      </div>
    </div>

    <!-- MAINTENANCE -->
    <div id="maintenance" class="section">
      <div class="section-header">
        <div><div class="section-title">Maintenance</div><div class="section-sub">Equipment maintenance logs</div></div>
      </div>
      <div class="table-card">
        <table>
          <thead><tr><th>ID</th><th>Equipment</th><th>Date</th><th>Description</th><th>Status</th></tr></thead>
          <tbody id="maintenance-body"></tbody>
        </table>
      </div>
    </div>

    <!-- STAFF -->
    <div id="staff" class="section">
      <div class="section-header">
        <div><div class="section-title">Staff</div><div class="section-sub">All gym staff members</div></div>
      </div>
      <div class="table-card">
        <table>
          <thead><tr><th>ID</th><th>Name</th><th>Role</th><th>Gym</th></tr></thead>
          <tbody id="staff-body"></tbody>
        </table>
      </div>
    </div>

    <!-- LOCKERS -->
    <div id="lockers" class="section">
      <div class="section-header">
        <div><div class="section-title">Lockers</div><div class="section-sub">Locker inventory</div></div>
      </div>
      <div class="table-card">
        <table>
          <thead><tr><th>ID</th><th>Locker Number</th><th>Gym</th></tr></thead>
          <tbody id="lockers-body"></tbody>
        </table>
      </div>
    </div>

    <!-- LOCKER ASSIGNMENTS -->
    <div id="locker-assignments" class="section">
      <div class="section-header">
        <div><div class="section-title">Locker Assignments</div><div class="section-sub">Locker assignments to members</div></div>
      </div>
      <div class="table-card">
        <table>
          <thead><tr><th>ID</th><th>Member</th><th>Locker</th><th>Gym</th><th>Date</th></tr></thead>
          <tbody id="locker-assignments-body"></tbody>
        </table>
      </div>
    </div>

  </div>

  <script src="script.js"></script>
</body>
</html>

*styles.css #code
*, *::before, *::after { 
  margin: 0; 
  padding: 0; 
  box-sizing: border-box; }

:root {
  --bg: #0f1117;
  --bg2: #161b27;
  --bg3: #1e2535;
  --border: #2a3347;
  --accent: #6366f1;
  --accent2: #818cf8;
  --text: #f1f5f9;
  --text2: #94a3b8;
  --text3: #64748b;
  --success: #10b981;
  --warning: #f59e0b;
  --danger: #ef4444;
  --sidebar-w: 240px;
}

body {
  font-family: 'Inter', sans-serif;
  background: var(--bg);
  color: var(--text);
  display: flex;
  min-height: 100vh;
  font-size: 14px;
}

/* ===== SIDEBAR ===== */
.sidebar {
  width: var(--sidebar-w);
  background: var(--bg2);
  border-right: 1px solid var(--border);
  height: 100vh;
  position: fixed;
  top: 0;
  left: 0;
  overflow-y: auto;
  padding-bottom: 24px;
}

.sidebar-logo {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 24px 20px 20px;
  border-bottom: 1px solid var(--border);
  margin-bottom: 8px;
}

.logo-icon {
  width: 36px;
  height: 36px;
  background: var(--accent);
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 18px;
  color: #fff;
  flex-shrink: 0;
}

.logo-title {
  font-weight: 700;
  font-size: 16px;
  color: var(--text);
  letter-spacing: 0.3px;
}

.logo-sub {
  font-size: 11px;
  color: var(--text3);
  margin-top: 1px;
}

.sidebar-section-label {
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 1.2px;
  color: var(--text3);
  padding: 16px 20px 6px;
  text-transform: uppercase;
}

.sidebar-nav {
  display: flex;
  flex-direction: column;
  padding: 0 10px;
  gap: 2px;
}

.nav-btn {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 9px 12px;
  border: none;
  background: transparent;
  color: var(--text2);
  border-radius: 8px;
  cursor: pointer;
  font-size: 13.5px;
  font-family: 'Inter', sans-serif;
  font-weight: 400;
  text-align: left;
  transition: all 0.15s;
  width: 100%;
}

.nav-btn:hover {
  background: var(--bg3);
  color: var(--text);
}

.nav-btn.active {
  background: rgba(99, 102, 241, 0.15);
  color: var(--accent2);
  font-weight: 500;
}

.nav-btn.active svg {
  stroke: var(--accent2);
}

.nav-btn svg {
  flex-shrink: 0;
  opacity: 0.7;
}

.nav-btn.active svg {
  opacity: 1;
}

/* ===== MAIN ===== */
.main {
  margin-left: var(--sidebar-w);
  flex: 1;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

/* ===== TOPBAR ===== */
.topbar {
  height: 60px;
  background: var(--bg2);
  border-bottom: 1px solid var(--border);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 28px;
  position: sticky;
  top: 0;
  z-index: 10;
}

.topbar-title {
  font-size: 16px;
  font-weight: 600;
  color: var(--text);
}

.topbar-right {
  display: flex;
  align-items: center;
  gap: 12px;
}

.topbar-badge {
  background: rgba(99,102,241,0.15);
  color: var(--accent2);
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: 500;
  border: 1px solid rgba(99,102,241,0.3);
}

/* ===== SECTIONS ===== */
.section {
  display: none;
  padding: 28px;
  animation: fadeIn 0.2s ease;
}

.section.active {
  display: block;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(6px); }
  to { opacity: 1; transform: translateY(0); }
}

/* ===== STAT GRID ===== */
.stat-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}

.stat-card {
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 22px 24px;
  transition: transform 0.15s;
}

.stat-card:hover {
  transform: translateY(-2px);
}

.stat-label {
  font-size: 12px;
  font-weight: 500;
  color: var(--text3);
  text-transform: uppercase;
  letter-spacing: 0.8px;
  margin-bottom: 10px;
}

.stat-value {
  font-size: 32px;
  font-weight: 700;
  color: var(--text);
  line-height: 1;
  margin-bottom: 6px;
}

.stat-desc {
  font-size: 12px;
  color: var(--text3);
}

/* ===== SECTION HEADER ===== */
.section-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  margin-bottom: 24px;
}

.section-title {
  font-size: 20px;
  font-weight: 600;
  color: var(--text);
}

.section-sub {
  font-size: 13px;
  color: var(--text3);
  margin-top: 3px;
}

/* ===== FORM CARD ===== */
.form-card {
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 22px 24px;
  margin-bottom: 20px;
}

.form-title {
  font-size: 13px;
  font-weight: 600;
  color: var(--text2);
  text-transform: uppercase;
  letter-spacing: 0.8px;
  margin-bottom: 16px;
}

.form-row {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  align-items: flex-end;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
  min-width: 160px;
  flex: 1;
}

.form-group label {
  font-size: 12px;
  font-weight: 500;
  color: var(--text2);
}

.form-group input {
  background: var(--bg3);
  border: 1px solid var(--border);
  color: var(--text);
  padding: 9px 12px;
  border-radius: 8px;
  font-size: 13px;
  font-family: 'Inter', sans-serif;
  outline: none;
  transition: border-color 0.15s;
}

.form-group input:focus {
  border-color: var(--accent);
}

.form-group input::placeholder {
  color: var(--text3);
}

.form-btn-group {
  justify-content: flex-end;
  flex: 0 0 auto;
  min-width: auto;
}

.btn-primary {
  background: var(--accent);
  color: #fff;
  border: none;
  padding: 10px 22px;
  border-radius: 8px;
  font-size: 13px;
  font-family: 'Inter', sans-serif;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.15s;
  white-space: nowrap;
}

.btn-primary:hover {
  background: #4f52d9;
}

/* ===== TABLE CARD ===== */
.table-card {
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: 12px;
  overflow: hidden;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: var(--bg3);
}

th {
  padding: 12px 16px;
  text-align: left;
  font-size: 11px;
  font-weight: 600;
  color: var(--text3);
  text-transform: uppercase;
  letter-spacing: 0.8px;
  border-bottom: 1px solid var(--border);
}

td {
  padding: 13px 16px;
  font-size: 13px;
  color: var(--text2);
  border-bottom: 1px solid rgba(42, 51, 71, 0.5);
}

tbody tr:last-child td {
  border-bottom: none;
}

tbody tr:hover {
  background: rgba(255,255,255,0.02);
}

tbody tr:hover td {
  color: var(--text);
}

/* Status badges */
td .badge {
  display: inline-block;
  padding: 2px 10px;
  border-radius: 20px;
  font-size: 11px;
  font-weight: 500;
}

.badge-active { background: rgba(16,185,129,0.15); color: #10b981; }
.badge-expired { background: rgba(239,68,68,0.15); color: #ef4444; }
.badge-pending { background: rgba(245,158,11,0.15); color: #f59e0b; }
.badge-completed { background: rgba(99,102,241,0.15); color: #818cf8; }
.badge-confirmed { background: rgba(16,185,129,0.15); color: #10b981; }
.badge-cancelled { background: rgba(239,68,68,0.15); color: #ef4444; }

/* Scrollbar */
::-webkit-scrollbar { width: 5px; height: 5px; }
::-webkit-scrollbar-track { background: var(--bg); }
::-webkit-scrollbar-thumb { background: var(--border); border-radius: 10px; }
::-webkit-scrollbar-thumb:hover { background: var(--text3); }

*script.js #code:
const API = 'https://friendly-carnival-97wwv6wg9vww29vwj-3000.app.github.dev/api';

const pageTitles = {
  dashboard: 'Dashboard', members: 'Members', trainers: 'Trainers',
  gyms: 'Gyms', plans: 'Membership Plans', enrollments: 'Enrollments',
  payments: 'Payments', classes: 'Classes', bookings: 'Bookings',
  attendance: 'Attendance', equipment: 'Equipment', maintenance: 'Maintenance',
  staff: 'Staff', lockers: 'Lockers', 'locker-assignments': 'Locker Assignments'
};

function showSection(name, btn) {
  document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
  document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
  document.getElementById(name).classList.add('active');
  document.getElementById('page-title').textContent = pageTitles[name] || name;
  if (btn) btn.classList.add('active');
  loadSection(name);
}

function showSectionByName(name) {
  document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
  document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
  document.getElementById(name).classList.add('active');
  document.getElementById('page-title').textContent = pageTitles[name] || name;
  const btn = document.querySelector(`.nav-btn[onclick="showSection('${name}', this)"]`);
  if (btn) btn.classList.add('active');
  loadSection(name);
}

function loadSection(name) {
  const map = {
    dashboard: loadDashboard, members: loadMembers, trainers: loadTrainers,
    gyms: loadGyms, plans: loadPlans, enrollments: loadEnrollments,
    payments: loadPayments, classes: loadClasses, bookings: loadBookings,
    attendance: loadAttendance, equipment: loadEquipment, maintenance: loadMaintenance,
    staff: loadStaff, lockers: loadLockers, 'locker-assignments': loadLockerAssignments
  };
  if (map[name]) map[name]();
}

function badge(status) {
  if (!status) return '—';
  return `<span class="badge badge-${status.toLowerCase()}">${status}</span>`;
}

function fmt(date) {
  return date ? date.slice(0, 10) : '—';
}

async function api(endpoint) {
  try {
    const r = await fetch(`${API}/${endpoint}`);
    return await r.json();
  } catch { return []; }
}

// ===== DASHBOARD =====
async function loadDashboard() {
  const [members, trainers, gyms, payments, classes, staff] = await Promise.all([
    api('members'), api('trainers'), api('gyms'),
    api('payments'), api('classes'), api('staff')
  ]);
  document.getElementById('total-members').textContent = members.length || 0;
  document.getElementById('total-trainers').textContent = trainers.length || 0;
  document.getElementById('total-gyms').textContent = gyms.length || 0;
  document.getElementById('total-payments').textContent = payments.length || 0;
  document.getElementById('total-classes').textContent = classes.length || 0;
  document.getElementById('total-staff').textContent = staff.length || 0;
}

// ===== MEMBERS =====
async function loadMembers() {
  const data = await api('members');
  document.getElementById('members-body').innerHTML = data.map(m =>
    `<tr><td>${m.member_id}</td><td>${m.name}</td><td>${m.email}</td><td>${m.phone}</td><td>${m.city_name || '—'}</td></tr>`
  ).join('') || '<tr><td colspan="5" style="text-align:center;color:var(--text3);padding:20px">No records found</td></tr>';
}

// ===== TRAINERS =====
async function loadTrainers() {
  const data = await api('trainers');
  document.getElementById('trainers-body').innerHTML = data.map(t =>
    `<tr><td>${t.trainer_id}</td><td>${t.name}</td><td>${t.specialization}</td><td>${t.gym_name || '—'}</td></tr>`
  ).join('') || '<tr><td colspan="4" style="text-align:center;color:var(--text3);padding:20px">No records found</td></tr>';
}

// ===== GYMS =====
async function loadGyms() {
  const data = await api('gyms');
  document.getElementById('gyms-body').innerHTML = data.map(g =>
    `<tr><td>${g.gym_id}</td><td>${g.gym_name}</td><td>${g.address}</td><td>${g.city_name || '—'}</td></tr>`
  ).join('') || '<tr><td colspan="4" style="text-align:center;color:var(--text3);padding:20px">No records found</td></tr>';
}

// ===== PLANS =====
async function loadPlans() {
  const data = await api('plans');
  document.getElementById('plans-body').innerHTML = data.map(p =>
    `<tr><td>${p.plan_id}</td><td>${p.plan_name}</td><td>${p.duration_days} days</td><td>Rs. ${p.price}</td><td>${p.gym_name || '—'}</td></tr>`
  ).join('') || '<tr><td colspan="5" style="text-align:center;color:var(--text3);padding:20px">No records found</td></tr>';
}

// ===== ENROLLMENTS =====
async function loadEnrollments() {
  const data = await api('enrollments');
  document.getElementById('enrollments-body').innerHTML = data.map(e =>
    `<tr><td>${e.enrollment_id}</td><td>${e.member_name}</td><td>${e.plan_name}</td><td>${fmt(e.start_date)}</td><td>${fmt(e.end_date)}</td><td>${badge(e.status)}</td></tr>`
  ).join('') || '<tr><td colspan="6" style="text-align:center;color:var(--text3);padding:20px">No records found</td></tr>';
}

// ===== PAYMENTS =====
async function loadPayments() {
  const data = await api('payments');
  document.getElementById('payments-body').innerHTML = data.map(p =>
    `<tr><td>${p.payment_id}</td><td>${p.member_name}</td><td>${p.plan_name}</td><td>Rs. ${p.amount}</td><td>${p.method}</td></tr>`
  ).join('') || '<tr><td colspan="5" style="text-align:center;color:var(--text3);padding:20px">No records found</td></tr>';
}

// ===== CLASSES =====
async function loadClasses() {
  const data = await api('classes');
  document.getElementById('classes-body').innerHTML = data.map(c =>
    `<tr><td>${c.class_id}</td><td>${c.class_name}</td><td>${c.trainer_name}</td><td>${c.gym_name}</td><td>${c.schedule_day}</td><td>${c.start_time}</td><td>${c.capacity}</td></tr>`
  ).join('') || '<tr><td colspan="7" style="text-align:center;color:var(--text3);padding:20px">No records found</td></tr>';
}

// ===== BOOKINGS =====
async function loadBookings() {
  const data = await api('bookings');
  document.getElementById('bookings-body').innerHTML = data.map(b =>
    `<tr><td>${b.booking_id}</td><td>${b.member_name}</td><td>${b.class_name}</td><td>${fmt(b.booking_date)}</td><td>${badge(b.status)}</td></tr>`
  ).join('') || '<tr><td colspan="5" style="text-align:center;color:var(--text3);padding:20px">No records found</td></tr>';
}

// ===== ATTENDANCE =====
async function loadAttendance() {
  const data = await api('attendance');
  document.getElementById('attendance-body').innerHTML = data.map(a =>
    `<tr><td>${a.attendance_id}</td><td>${a.member_name}</td><td>${a.gym_name}</td><td>${a.check_in ? a.check_in.slice(0,16).replace('T',' ') : '—'}</td></tr>`
  ).join('') || '<tr><td colspan="4" style="text-align:center;color:var(--text3);padding:20px">No records found</td></tr>';
}

// ===== EQUIPMENT =====
async function loadEquipment() {
  const data = await api('equipment');
  document.getElementById('equipment-body').innerHTML = data.map(e =>
    `<tr><td>${e.equipment_id}</td><td>${e.equipment_name}</td><td>${e.category}</td><td>${e.gym_name}</td></tr>`
  ).join('') || '<tr><td colspan="4" style="text-align:center;color:var(--text3);padding:20px">No records found</td></tr>';
}

// ===== MAINTENANCE =====
async function loadMaintenance() {
  const data = await api('maintenance');
  document.getElementById('maintenance-body').innerHTML = data.map(m =>
    `<tr><td>${m.maintenance_id}</td><td>${m.equipment_name}</td><td>${fmt(m.maintenance_date)}</td><td>${m.description}</td><td>${badge(m.status)}</td></tr>`
  ).join('') || '<tr><td colspan="5" style="text-align:center;color:var(--text3);padding:20px">No records found</td></tr>';
}

// ===== STAFF =====
async function loadStaff() {
  const data = await api('staff');
  document.getElementById('staff-body').innerHTML = data.map(s =>
    `<tr><td>${s.staff_id}</td><td>${s.name}</td><td>${s.role}</td><td>${s.gym_name}</td></tr>`
  ).join('') || '<tr><td colspan="4" style="text-align:center;color:var(--text3);padding:20px">No records found</td></tr>';
}

// ===== LOCKERS =====
async function loadLockers() {
  const data = await api('lockers');
  document.getElementById('lockers-body').innerHTML = data.map(l =>
    `<tr><td>${l.locker_id}</td><td>${l.locker_number}</td><td>${l.gym_name}</td></tr>`
  ).join('') || '<tr><td colspan="3" style="text-align:center;color:var(--text3);padding:20px">No records found</td></tr>';
}

// ===== LOCKER ASSIGNMENTS =====
async function loadLockerAssignments() {
  const data = await api('locker-assignments');
  document.getElementById('locker-assignments-body').innerHTML = data.map(la =>
    `<tr><td>${la.assignment_id}</td><td>${la.member_name}</td><td>${la.locker_number}</td><td>${la.gym_name}</td><td>${fmt(la.assigned_date)}</td></tr>`
  ).join('') || '<tr><td colspan="5" style="text-align:center;color:var(--text3);padding:20px">No records found</td></tr>';
}

loadDashboard();
