# EC2 par IAM Role attach karna (Terraform ke liye)

Access keys ke bajaye EC2 instance par **IAM Role** attach karna recommended tareeqa hai. Koi key banani, save karni ya leak hone ka khatra nahi hota.

---

## Option 1: IAM Role attach karein (recommended, koi key nahi chahiye)

1. AWS Console → **EC2** → apna instance select karein.
2. **Actions → Security → Modify IAM role**.
3. Koi role select karein jis mein Terraform ke liye zaroori permissions hon.
   - Agar role nahi hai to: **IAM → Roles → Create role → EC2 select karein → permissions attach karein**, phir yahan select karein.
4. **Update IAM role** dabayein.

---

## IAM Role create karna

### Step 1: Select trusted entity

1. **AWS service** selected rehne dein.
2. Isi page par neeche scroll karein, **Use case** section aayega.
3. Dropdown mein **EC2** select karein, aur neeche wale options mein se pehla **EC2** (radio button) choose karein.
4. **Next** dabayein.

### Step 2: Add permissions

Role ko wo permissions deni hain jo Terraform ko chahiye. Ye is par depend karta hai ke Terraform kya banayega:

- **Sirf seekhne/testing ke liye:** `AdministratorAccess` search karke tick kar dein. Ye sab kuch allow karta hai, isliye sirf test account mein use karein.
- **Specific kaam ke liye (behtar):** Sirf wahi policies lagayein jo chahiye, jaise:
  - `AmazonEC2FullAccess`
  - `AmazonS3FullAccess`
  - `AmazonVPCFullAccess`
  - `IAMReadOnlyAccess`

Phir **Next** dabayein.

### Step 3: Name, review, and create

1. **Role name** likhein, jaise `terraform-ec2-role`.
2. Neeche review karke **Create role** dabayein.

---

## Role banne ke baad EC2 se attach karein

1. EC2 Console → apna instance select karein.
2. **Actions → Security → Modify IAM role**.
3. Dropdown se `terraform-ec2-role` select karein.
4. **Update IAM role** dabayein.

---

## Verify karein

Server par (1-2 minute baad) ye command chalayein:

```bash
aws sts get-caller-identity
```

Output mein role ka ARN aana chahiye, jaise:

```
arn:aws:sts::<account-id>:assumed-role/terraform-ec2-role/i-xxxxxxxxxxxx
```

---

## Terraform chalayein

```bash
cd ~/mod
terraform init
terraform plan
terraform apply
```

## Troubleshooting

- **`AccessDenied` / `UnauthorizedOperation`:** Role ko us action ki permission nahi hai. Error mein likhi action (jaise `ec2:RunInstances`) ki policy **IAM → Roles → terraform-ec2-role → Add permissions** se add karein.
- **Provider block mein `access_key` / `secret_key` hardcoded hon:** Unhein hata dein, warna Terraform role ke bajaye wo keys use karega.
