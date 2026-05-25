-- 1. ตารางระบบสื่อสาร (โทรฟรี/ข้อความ)
create table communications (
  id bigint generated always as identity primary key,
  target_user text,
  message text,
  created_at timestamp with time zone default timezone('utc'::text, now()) not null
);

-- 2. ตารางวิดีโอโต้ตอบอัตโนมัติ
create table videos (
  id bigint generated always as identity primary key,
  topic text,
  video_url text,
  created_at timestamp with time zone default timezone('utc'::text, now()) not null
);

-- 3. ตารางตั้งค่าการไลฟ์สด
create table lives (
  id bigint generated always as identity primary key,
  title text,
  stream_key text,
  created_at timestamp with time zone default timezone('utc'::text, now()) not null
);

-- 4. ตารางเพิ่มสินค้าเข้าหน้าร้าน
create table products (
  id bigint generated always as identity primary key,
  name text,
  price numeric,
  created_at timestamp with time zone default timezone('utc'::text, now()) not null
);

-- 5. ตารางเปิดใช้พรีเมียม (ระบบเก็บค่าธรรมเนียมของคุณ)
create table premium_activations (
  id bigint generated always as identity primary key,
  feature text,
  fee_detail text,
  created_at timestamp with time zone default timezone('utc'::text, now()) not null
);
# Friend-talk
การเดินทางที่มั่นคงสูงสุด
