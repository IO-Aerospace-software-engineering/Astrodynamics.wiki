## Matrix
### Initialization
```C++
	IO::SDK::Math::Matrix mat(3, 4);
	ASSERT_EQ(3, mat.GetRowsSize());
	ASSERT_EQ(4, mat.GetColumsSize());
	ASSERT_EQ(0.0, mat.GetValue(0, 0));
	ASSERT_EQ(0.0, mat.GetValue(2, 3));


	double array[3][3]{ {0,1,2},{3,4,5},{6,7,8} };

	double** arrayCmat;
	arrayCmat = new double* [3];
	for (int i = 0; i < 3; i++)
		arrayCmat[i] = new double[3]{};

	for (size_t i = 0; i < 3; i++)
	{
		for (size_t j = 0; j < 3; j++)
		{
			arrayCmat[i][j] = array[i][j];
		}
	}

	IO::SDK::Math::Matrix matFromArr(3, 3, arrayCmat);

	for (size_t i = 0; i < 3; i++)
	{
		for (size_t j = 0; j < 3; j++)
		{
			ASSERT_DOUBLE_EQ(i * 3 + j, matFromArr.GetValue(i, j));
		}
	}
```

### SetValue
```C++
	IO::SDK::Math::Matrix mat(3, 4);
	mat.SetValue(1, 2, 54.0);
	ASSERT_EQ(54.0, mat.GetValue(1, 2));

```

TEST(Matrix, OutOfrange
```C++
	IO::SDK::Math::Matrix mat(3, 4);
	ASSERT_THROW(mat.SetValue(3, 2, 3.0), IO::SDK::Exception::SDKException);
	ASSERT_THROW(mat.SetValue(2, 4, 5.0), IO::SDK::Exception::SDKException);
	ASSERT_THROW(mat.GetValue(3, 2), IO::SDK::Exception::SDKException);
	ASSERT_THROW(mat.GetValue(2, 4), IO::SDK::Exception::SDKException);
```

### Multiply
```C++
	IO::SDK::Math::Matrix mat(2, 2);
	IO::SDK::Math::Matrix mat2(2, 2);
	mat.SetValue(0, 0, 2.0);
	mat.SetValue(0, 1, 3.0);
	mat.SetValue(1, 0, 4.0);
	mat.SetValue(1, 1, 5.0);

	mat2.SetValue(0, 0, 6.0);
	mat2.SetValue(0, 1, 7.0);
	mat2.SetValue(1, 0, 8.0);
	mat2.SetValue(1, 1, 9.0);

	auto res = mat.Multiply(mat2);

	ASSERT_DOUBLE_EQ(36.0, res.GetValue(0, 0));
	ASSERT_DOUBLE_EQ(41.0, res.GetValue(0, 1));
	ASSERT_DOUBLE_EQ(64.0, res.GetValue(1, 0));
	ASSERT_DOUBLE_EQ(73.0, res.GetValue(1, 1));

```

### Transpose
```C++
	IO::SDK::Math::Matrix mat(2, 2);
	mat.SetValue(0, 0, 2.0);
	mat.SetValue(0, 1, 3.0);
	mat.SetValue(1, 0, 4.0);
	mat.SetValue(1, 1, 5.0);

	auto res = mat.Transpose();

	ASSERT_DOUBLE_EQ(2.0, res.GetValue(0, 0));
	ASSERT_DOUBLE_EQ(4.0, res.GetValue(0, 1));
	ASSERT_DOUBLE_EQ(3.0, res.GetValue(1, 0));
	ASSERT_DOUBLE_EQ(5.0, res.GetValue(1, 1));

```

### Copy
```C++
	IO::SDK::Math::Matrix mat(2, 2);
	mat.SetValue(0, 0, 2.0);
	mat.SetValue(0, 1, 3.0);
	mat.SetValue(1, 0, 4.0);
	mat.SetValue(1, 1, 5.0);

	IO::SDK::Math::Matrix mat2(mat);

	auto raw=mat.GetRawData();
	auto raw2=mat2.GetRawData();
	
for (size_t i = 0; i < 2; i++)
{
	for (size_t j = 0; j < 2; j++)
	{
		ASSERT_DOUBLE_EQ(raw[i][j],raw2[i][j]);
	}
	
}

```
## Vector3D
### Initialization
```C++
	IO::SDK::Math::Vector3D vector(1.0, 2.0, 3.0);
	ASSERT_DOUBLE_EQ(1.0, vector.GetX());
	ASSERT_DOUBLE_EQ(2.0, vector.GetY());
	ASSERT_DOUBLE_EQ(3.0, vector.GetZ());
```

### Magnitude
```C++
	IO::SDK::Math::Vector3D vector(2.0, 3.0, 4.0);
	ASSERT_DOUBLE_EQ(5.3851648071345037, vector.Magnitude());
```

### Add
```C++
	IO::SDK::Math::Vector3D vector(2.0, 3.0, 4.0);
	IO::SDK::Math::Vector3D vector2(1.0, 2.0, 3.0);
	auto res = vector + vector2;

	ASSERT_DOUBLE_EQ(3.0, res.GetX());
	ASSERT_DOUBLE_EQ(5.0, res.GetY());
	ASSERT_DOUBLE_EQ(7.0, res.GetZ());
```

### Substract
```C++
	IO::SDK::Math::Vector3D vector(2.0, 33.0, 4.0);
	IO::SDK::Math::Vector3D vector2(10.0, 2.0, -3.0);
	auto res = vector - vector2;

	ASSERT_DOUBLE_EQ(-8.0, res.GetX());
	ASSERT_DOUBLE_EQ(31.0, res.GetY());
	ASSERT_DOUBLE_EQ(7.0, res.GetZ());
```

### Multiply
```C++
	IO::SDK::Math::Vector3D vector(2.0, 33.0, -4.0);

	auto res = vector * 10;

	ASSERT_DOUBLE_EQ(20.0, res.GetX());
	ASSERT_DOUBLE_EQ(330.0, res.GetY());
	ASSERT_DOUBLE_EQ(-40.0, res.GetZ());
```

### Divide
```C++
	IO::SDK::Math::Vector3D vector(2.0, 34.0, 4.0);
	auto res = vector / -2;

	ASSERT_DOUBLE_EQ(-1, res.GetX());
	ASSERT_DOUBLE_EQ(-17.0, res.GetY());
	ASSERT_DOUBLE_EQ(-2.0, res.GetZ());
```

### CrossProduct
```C++
	IO::SDK::Math::Vector3D vector(2.0, 3.0, 4.0);
	IO::SDK::Math::Vector3D vector2(5.0, 6.0, 7.0);
	auto res = vector.CrossProduct(vector2);

	ASSERT_DOUBLE_EQ(-3.0, res.GetX());
	ASSERT_DOUBLE_EQ(6.0, res.GetY());
	ASSERT_DOUBLE_EQ(-3.0, res.GetZ());
```

### DotProduct
```C++
	IO::SDK::Math::Vector3D vector(2.0, 3.0, 4.0);
	IO::SDK::Math::Vector3D vector2(5.0, 6.0, 7.0);
	auto res = vector.DotProduct(vector2);

	ASSERT_DOUBLE_EQ(56.0, res);
```

### Normalize
```C++
	IO::SDK::Math::Vector3D vector(2.0, 3.0, 4.0);
	auto res = vector.Normalize();

	ASSERT_DOUBLE_EQ(0.37139067635410372, res.GetX());
	ASSERT_DOUBLE_EQ(0.55708601453115558, res.GetY());
	ASSERT_DOUBLE_EQ(0.74278135270820744, res.GetZ());
	ASSERT_DOUBLE_EQ(1.0, res.Magnitude());

	IO::SDK::Math::Vector3D vectorZero(0.0, 0.0, 0.0);
	ASSERT_THROW(vectorZero.Normalize(), std::exception);
```

### GetAngle
```C++
	IO::SDK::Math::Vector3D vector(2.0, 3.0, 4.0);
	IO::SDK::Math::Vector3D vector2(5.0, 6.0, 7.0);
	auto res = vector.GetAngle(vector2);

	ASSERT_DOUBLE_EQ(0.13047716072476959, res);

	IO::SDK::Math::Vector3D vector3(0.0, 3.0, 0.0);
	IO::SDK::Math::Vector3D vector4(-1.0, 0.0, 0.0);
	res = vector3.GetAngle(vector4);
	ASSERT_DOUBLE_EQ(IO::SDK::Constants::PI2, res);

	IO::SDK::Math::Vector3D vector5(0.0, 3.0, 0.0);
	IO::SDK::Math::Vector3D vector6(1.0, 0.0, 0.0);
	res = vector5.GetAngle(vector6);
	ASSERT_DOUBLE_EQ(IO::SDK::Constants::PI2, res);
```

### Rotate
```C++
	IO::SDK::Math::Vector3D vector(1.0, 0.0, 0.0);
	IO::SDK::Math::Quaternion q(IO::SDK::Math::Vector3D(0.0, 0.0, 1.0), IO::SDK::Constants::PI2);
	auto res = vector.Rotate(q);

	ASSERT_NEAR(0.0, res.GetX(), 1E-07);
	ASSERT_NEAR(1.0, res.GetY(), 1E-07);
	ASSERT_NEAR(0.0, res.GetZ(), 1E-09);

	IO::SDK::Math::Quaternion q1(IO::SDK::Math::Vector3D(0.0, 0.0, 1.0), -IO::SDK::Constants::PI2);
	res = vector.Rotate(q1);

	ASSERT_NEAR(0.0, res.GetX(), 1E-07);
	ASSERT_NEAR(-1.0, res.GetY(), 1E-07);
	ASSERT_NEAR(0.0, res.GetZ(), 1E-09);

	IO::SDK::Math::Quaternion q2(IO::SDK::Math::Vector3D(0.0, 0.0, 1.0), IO::SDK::Constants::PI);
	res = vector.Rotate(q2);

	ASSERT_NEAR(-1.0, res.GetX(), 1E-07);
	ASSERT_NEAR(0.0, res.GetY(), 1E-07);
	ASSERT_NEAR(0.0, res.GetZ(), 1E-09);

	IO::SDK::Math::Quaternion q3(IO::SDK::Math::Vector3D(0.0, 1.0, 1.0).Normalize(), IO::SDK::Constants::PI2);
	res = vector.Rotate(q3);

	ASSERT_NEAR(0.0, res.GetX(), 1E-07);
	ASSERT_NEAR(0.70710676908493031, res.GetY(), 1E-07);
	ASSERT_NEAR(-0.70710676908493031, res.GetZ(), 1E-09);

	IO::SDK::Math::Quaternion q4(IO::SDK::Math::Vector3D(1.0, 1.0, 1.0).Normalize(), IO::SDK::Constants::PI2);
	res = vector.Rotate(q4);

	ASSERT_NEAR(0.33333330353101093, res.GetX(), 1E-07);
	ASSERT_NEAR(0.91068359264203003, res.GetY(), 1E-07);
	ASSERT_NEAR(-0.24401692597536345, res.GetZ(), 1E-09);
```

### To
```C++
	IO::SDK::Math::Vector3D refVector(0.0, 0.0, 1.0);
	IO::SDK::Math::Vector3D vector(1.0, 0.0, 0.0);

	auto q = vector.To(refVector);

	auto vRes = vector.Rotate(q.Normalize());

	ASSERT_NEAR(0.0, vRes.GetX(), 1e-07);
	ASSERT_NEAR(0.0, vRes.GetY(), 1e-07);
	ASSERT_NEAR(1.0, vRes.GetZ(), 1e-07);
```

### Reverse
```C++
	IO::SDK::Math::Vector3D refVector(1.0, 1.0, 1.0);

	auto vRes = refVector.Reverse();

	ASSERT_DOUBLE_EQ(-1.0, vRes.GetX());
	ASSERT_DOUBLE_EQ(-1.0, vRes.GetY());
	ASSERT_DOUBLE_EQ(-1.0, vRes.GetZ());
```
## Quaterion
### Initialization
```C++
	IO::SDK::Math::Quaternion q(1.0, 2.0, 3.0, 4.0);
	ASSERT_DOUBLE_EQ(1.0, q.GetQ0());
	ASSERT_DOUBLE_EQ(2.0, q.GetQ1());
	ASSERT_DOUBLE_EQ(3.0, q.GetQ2());
	ASSERT_DOUBLE_EQ(4.0, q.GetQ3());

	IO::SDK::Math::Quaternion qx({1.0, 0.0, 0.0}, IO::SDK::Constants::DEG_RAD * 40.0);
	ASSERT_DOUBLE_EQ(0.93969262078590843, qx.GetQ0());
	ASSERT_DOUBLE_EQ(0.34202014332566871, qx.GetQ1());
	ASSERT_DOUBLE_EQ(0.0, qx.GetQ2());
	ASSERT_DOUBLE_EQ(0.0, qx.GetQ3());

	IO::SDK::Math::Quaternion qy({0.0, 1.0, 0.0}, IO::SDK::Constants::DEG_RAD * 40.0);
	ASSERT_DOUBLE_EQ(0.93969262078590843, qy.GetQ0());
	ASSERT_DOUBLE_EQ(0.0, qy.GetQ1());
	ASSERT_DOUBLE_EQ(0.34202014332566871, qy.GetQ2());
	ASSERT_DOUBLE_EQ(0.0, qy.GetQ3());

	IO::SDK::Math::Quaternion qz({0.0, 0.0, 1.0}, IO::SDK::Constants::DEG_RAD * 40.0);
	ASSERT_DOUBLE_EQ(0.93969262078590843, qz.GetQ0());
	ASSERT_DOUBLE_EQ(0.0, qz.GetQ1());
	ASSERT_DOUBLE_EQ(0.0, qz.GetQ2());
	ASSERT_DOUBLE_EQ(0.34202014332566871, qz.GetQ3());

	IO::SDK::Math::Quaternion qall(IO::SDK::Math::Vector3D(1.0, 1.0, 1.0).Normalize(), IO::SDK::Constants::DEG_RAD * 40.0);
	ASSERT_DOUBLE_EQ(0.93969262078590843, qall.GetQ0());
	ASSERT_DOUBLE_EQ(0.19746542181734925, qall.GetQ1());
	ASSERT_DOUBLE_EQ(0.19746542181734925, qall.GetQ2());
	ASSERT_DOUBLE_EQ(0.19746542181734925, qall.GetQ3());
```

### Multiply
```C++
	IO::SDK::Math::Quaternion qx({1.0, 0.0, 0.0}, IO::SDK::Constants::DEG_RAD * 40.0);
	IO::SDK::Math::Quaternion qy({0.0, 1.0, 0.0}, IO::SDK::Constants::DEG_RAD * 40.0);

	auto qres = qx * qy;
	ASSERT_DOUBLE_EQ(0.88302222155948906, qres.GetQ0());
	ASSERT_DOUBLE_EQ(0.32139380484326968, qres.GetQ1());
	ASSERT_DOUBLE_EQ(0.32139380484326968, qres.GetQ2());
	ASSERT_DOUBLE_EQ(0.11697777844051097, qres.GetQ3());

	qres = qx.Multiply(qy);
	ASSERT_DOUBLE_EQ(0.88302222155948906, qres.GetQ0());
	ASSERT_DOUBLE_EQ(0.32139380484326968, qres.GetQ1());
	ASSERT_DOUBLE_EQ(0.32139380484326968, qres.GetQ2());
	ASSERT_DOUBLE_EQ(0.11697777844051097, qres.GetQ3());
```

### GetMatrix
```C++
	IO::SDK::Math::Quaternion qx(IO::SDK::Math::Vector3D(1.0, 0.0, 1.0).Normalize(), IO::SDK::Constants::DEG_RAD * 40.0);

	auto mtx = qx.GetMatrix();
	ASSERT_DOUBLE_EQ(0.88302222155948906, mtx.GetValue(0, 0));
	ASSERT_DOUBLE_EQ(-0.45451947767204359, mtx.GetValue(0, 1));
	ASSERT_DOUBLE_EQ(0.11697777844051094, mtx.GetValue(0, 2));
	ASSERT_DOUBLE_EQ(0.45451947767204359, mtx.GetValue(1, 0));
	ASSERT_DOUBLE_EQ(0.76604444311897812, mtx.GetValue(1, 1));
	ASSERT_DOUBLE_EQ(-0.45451947767204359, mtx.GetValue(1, 2));
	ASSERT_DOUBLE_EQ(0.11697777844051094, mtx.GetValue(2, 0));
	ASSERT_DOUBLE_EQ(0.45451947767204359, mtx.GetValue(2, 1));
	ASSERT_DOUBLE_EQ(0.88302222155948906, mtx.GetValue(2, 2));
```

### Magnitude
```C++
	IO::SDK::Math::Quaternion qx(IO::SDK::Constants::DEG_RAD * 40.0, 2.0, 2.0, 2.0);

	auto res = qx.Magnitude();
	ASSERT_DOUBLE_EQ(3.5337498315045921, res);
```

### Normalize
```C++
	IO::SDK::Math::Quaternion qx(IO::SDK::Constants::DEG_RAD * 40.0, 2.0, 2.0, 2.0);

	auto res = qx.Normalize();
	ASSERT_DOUBLE_EQ(0.19756115573707231, res.GetQ0());
	ASSERT_DOUBLE_EQ(0.56597102097305074, res.GetQ1());
	ASSERT_DOUBLE_EQ(0.56597102097305074, res.GetQ2());
	ASSERT_DOUBLE_EQ(0.56597102097305074, res.GetQ3());
```

### Conjugate
```C++
	IO::SDK::Math::Quaternion qx(IO::SDK::Constants::DEG_RAD * 40.0, 2.0, 2.0, 2.0);

	auto res = qx.Conjugate();
	ASSERT_DOUBLE_EQ(IO::SDK::Constants::DEG_RAD * 40.0, res.GetQ0());
	ASSERT_DOUBLE_EQ(-2.0, res.GetQ1());
	ASSERT_DOUBLE_EQ(-2.0, res.GetQ2());
	ASSERT_DOUBLE_EQ(-2.0, res.GetQ3());
```

### Assignment
```C++
	IO::SDK::Math::Quaternion q(1.0, 2.0, 3.0, 4.0);
	IO::SDK::Math::Quaternion q2(9.0, 7.0, 43.0, 1.0);
	q2 = q;
	ASSERT_DOUBLE_EQ(1.0, q2.GetQ0());
	ASSERT_DOUBLE_EQ(2.0, q2.GetQ1());
	ASSERT_DOUBLE_EQ(3.0, q2.GetQ2());
	ASSERT_DOUBLE_EQ(4.0, q2.GetQ3());
```