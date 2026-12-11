# Final Examination Submission — INFOMAN1 Week 18

## 1. Student & Submission Details

- **Student Name:** PALABAY IRA
- **Student ID:** 2510994
- **Date Submitted:** 10/12/2026

---

## 2. Repository & Application Cross-References

- **Database Release Repository URL:** `https://github.com/CodePilot69/Infoman1.git`
- **Week 18 Submission Folder Path:** `https://github.com/CodePilot69/Infoman1.git/tree/main/week18`
- **Release SQL Bundle Path:** `week18/release/` (`schema.sql`, `seed.sql`, `views.sql`, `access_control.sql`, `transactions.sql`, `execution_order.md`)
- **Final Application Repository URL:** `https://github.com/CodePilot69/webdev2`
- **Frozen Application Branch & Path:** `finals` (`https://github.com/CodePilot69/webdev2/tree/finals`)

---

## 3. Unlisted Walkthrough Video & Chapter Index

- **YouTube Unlisted Video URL:** `https://youtu.be/2TD9niGqVFo`
- **Signed-Out Playback Check:** Verified playable in an Incognito browser window with clear screen capture and audible narration.

---

## 4. Known Limitations

1. **Simulated Payment Processing:** Orders placed through `/api/orders` immediately reserve stock and save with `status = 'CONFIRMED'` without connecting to an external payment gateway.
2. **Single-Node Local Environment:** Verified locally on MySQL `9.7.2` (`localhost:3307`) and Spring Boot `3.2.3` (`localhost:8080`) without TLS certificates or multi-node database replication.
3. **Manual Credential Replacement at Setup:** `week18/release/access_control.sql` uses `<TARGET_DB>` and `<YOUR_LOCAL_*_PASSWORD>` placeholders so no passwords are committed to Git; local operators supply their own credentials via environment variables (`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `APP_SEED_*`).
4. **Co-Located Reference Tables in `schema.sql`:** Alongside the 5 core retail tables (`user_profiles`, `users`, `products`, `customer_orders`, `order_items`), `schema.sql` retains the 5 earlier academic/HR reference tables (`departments`, `employees`, `students`, `courses`, `enrollments`) so Hibernate `spring.jpa.hibernate.ddl-auto=validate` passes across all 10 JPA entities in the `webdev2` codebase.