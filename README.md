# Monitoring Distribusi

## Jalankan di laptop (folder ini)
    pip install -r backend/requirements.txt
    export SECRET_KEY=$(python -c "import secrets;print(secrets.token_hex(32))")
    python backend/main.py adduser admin admin
    python backend/main.py adduser budi teknisi
    uvicorn main:app --app-dir backend
Buka http://127.0.0.1:8000 (bukan Live Server).
PowerShell: $env:SECRET_KEY="teks-acak-panjang-minimal-32-karakter"

## Online (prototipe, DATA SIMULASI saja): Render + Supabase
1. Buat project Supabase, salin connection string "Session pooler" (DATABASE_URL).
2. Di laptop, set DATABASE_URL dan SECRET_KEY, lalu jalankan adduser seperti di atas.
3. Push folder ini ke repo GitHub PRIVATE.
4. Render > New Web Service:
   - Build: pip install -r backend/requirements.txt
   - Start: uvicorn main:app --app-dir backend --host 0.0.0.0 --port $PORT
   - Environment: SECRET_KEY, DATABASE_URL
Jangan pakai SQLite di Render free: datanya hilang.

## Pemakaian
Data awal kosong. Admin: "Import Data" untuk titik peta, tab Tagging untuk aset.
