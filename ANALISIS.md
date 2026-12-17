# Analisis Kasus: Tim dengan 15 Developer

## 1. Identifikasi Masalah

- 15 developer, semua commit langsung ke main
- Tidak ada CI/CD
- Test coverage 25%
- Bug production setiap minggu

| #   | Masalah                   | Dampak                                       |
| --- | ------------------------- | -------------------------------------------- |
| 1   | Tidak ada branch strategy | Perubahan saling menimpa, sulit rollback     |
| 2   | Tidak ada code review     | Bug dan kode tidak standar lolos ke main     |
| 3   | Tidak ada CI/CD           | Testing manual, rilis lambat dan rawan error |
| 4   | Coverage rendah 25%       | Regresi tidak terdeteksi                     |
| 5   | Tidak ada standar kode    | Kualitas tidak konsisten                     |

## 2. Root Cause

- Tidak ada kesepakatan alur kerja Git
- Tidak ada otomasi pengujian
- Tidak ada budaya review
- Tidak ada target kualitas minimum

## 3. Roadmap Perbaikan

### 30 Hari Pertama

- Branch strategy: main, develop, feature/_, hotfix/_
- Wajib Pull Request + minimal 1 reviewer
- Aktifkan CI: lint, test, coverage
- Target coverage 50%

### 60 Hari

- Target coverage 70%
- Wajib test untuk fitur/bugfix baru
- Code review checklist
- Conventional commit

### 90 Hari

- Target coverage 80%
- Branch protection di main
- CI wajib hijau sebelum merge
- Monitoring bug production mingguan

## 4. Rekomendasi Teknis

- GitHub Actions untuk CI
- Jest untuk unit test
- ESLint + Prettier untuk standar kode
- Protected branch + required status checks

## 5. Metrik Keberhasilan

- Coverage >= 80%
- Bug production turun 50%
- Semua merge lewat PR
- CI hijau sebelum merge
