# Refactored data storage

## Introduction

Most of the data types handled in the aqsis pipeline (floats, vectors, hpoints, matrices, colors and arrays of these) can be represented at the most basic level by an array of floats. For instance, a vector can be represented with an array of three floats, a matrix with an array of 16 floats, etc.

Even though the underlying representation is the same for all the types listed above, the aqsis pipeline treats them as distinct C++ types. In some cases this makes a lot of sense. For instance, in geometric computations we want to treat the “P” primitive variable (primvar) as a 3D vector with all the appropriate vector operations, rather than as a raw array.

In other cases having distinct C++ types for the various types of data handled by the pipeline is a drawback rather than an asset. For example, when interpolating primvars across geometric primitives (gprims) we need to handle each of the primvars separately since they are distinct C++ types. This often implies the use of C++ template functions for operations which act in the *same* way on the underlying data. In particular, note that linear interpolation works in the same way on the underlying representation for all RI types except hpoint. In principle then, the linear interpolation code for all these types is the same - we don't need a version for each type.

Luckily, we can have it both ways: it's possible to store data in type-independent format as an array of floats, but create a “view” of the data which treats the float array as a given C++ type. This page describes the mechanism.

### Example Usage

Here an example of how the facility might be used. This presupposes the existance of several C++ types which are described in detail in the implementation section.

``` C++
const int floatsPerVector = 3;
int numVectors = 100;

// Create an array which will hold the representation.
std::vector<float> storage(floatsPerVector*numVectors, 0);

// Construct a "view" onto the array, which treats it as an array of 3D
// vectors.
View<RefVec3D> view(&storage[0], floatsPerVector);

// We can assign to elements of the array
view[42] = Vec3D(1,0,0);
// ...

// Suppose we wanted to transform the vectors in view into a cross product
// with the vector Vec3D(1,0,0) Here we go:
for(int i = 0; i < numVectors; ++i)
	view[i] = Vec3D(1,0,0) % view[i];
```

### Implementation

#### Vector classes

To make the example above work, we need two distinct types of 3D vectors: Vectors which own the associated storage for their components (`Vec3D`) and vectors which simply hold a reference to the storage (`RefVec3D`). Since the implementation of these types is essentially the same, they're implemented as a `BasicVec` type, parametrised by the storage mechanism using C++ templates. Here's a very simplified version of `BasicVec` sufficient for the above example:

``` C++
/** A vector class, with the storage scheme abstracted away into the template
 * parameter DataT.
 */
template<typename DataT>
class BasicVec
{
	private:
		/// Data storage. DataT is required to have an accessible member, v,
		/// which is a pointer to the first element of the vector data.
		DataT m_data;
	public:
		/// Constructors
		BasicVec()
			: m_data()
		{ }
		/// Construct from a pointer to initial data.
		BasicVec(float* v)
			: m_data(v)
		{ }
		/// Construct from a set of numbers for the componenets.
		BasicVec(float x, float y, float z)
			: m_data(x,y,z)
		{ }

		//--------------------------------------------------
		/// component access
		float& x() { return m_data.v[0]; }
		float& y() { return m_data.v[1]; }
		float& z() { return m_data.v[2]; }
		const float& x() const { return m_data.v[0]; }
		const float& y() const { return m_data.v[1]; }
		const float& z() const { return m_data.v[2]; }

		//--------------------------------------------------
		/// Selected arithmetic operators
		template<typename DataT2>
		BasicVec<Data> operator+(const BasicVec<DataT2>& rhs) const
		{
			return BasicVec<Data>(
				x() + rhs.x(),
				y() + rhs.y(),
				z() + rhs.z()
			);
		}
		// Cross product
		template<typename DataT2>
		BasicVec<Data> operator%(const BasicVec<DataT2>& rhs) const
		{
			return BasicVec<Data>(
				y()*rhs.z() - z()*rhs.y(),
				z()*rhs.y() - y()*rhs.z(),
				x()*rhs.y() - y()*rhs.z()
			);
		}

		//--------------------------------------------------
		// Assignment operator
		template<typename DataT2>
		BasicVec<DataT>& operator=(const BasicVec<DataT2>& rhs)
		{
			x() = rhs.x();
			y() = rhs.y();
			z() = rhs.z();
			return *this;
		}
};
```

Given this definition, we still need to specify the data storage mechanism - the template parameter DataT above. First, here's the data storage struct a definition for `Vec3D` - this is an **owner** for vector data. The appropriate typedef for `Vec3D` is also shown.

``` C++
struct Vec3dData
{
	float v[3];

	/// Trivial constructors
	Data() { v[0] = v[1] = v[2] = 0; }
	Data(float* vIn)  { v[0] = vIn[0]; v[1] = vIn[1]; v[2] = vIn[2]; }
	Data(float x, float y, float z)  { v[0] = x; v[1] = y; v[2] = z; }
};

typedef BasicVec<Vec3dData> Vec3D;
```

Similarly, here's the data storage struct and typedef for `RefVec3D`. In this case, the data storage mechanism is simply a pointer to data held elsewhere.

``` C++
struct Vec3dDataRef
{
	float* v;
	DataRef(float* vIn)
		: v(vIn)
	{ }
};

typedef BasicVec<Vec3dDataRef> RefVec3D;
```

Whenever we want to create a standalone vector (as a local variable for instance), the appropriate type should be `Vec3D`. `RefVec3D` is mainly useful in conjunction with the View class defined below.
Views of `float[]` storage as a C++ type

A minimal “view” class can now be defined. It takes a `float*` representing the storage array, and a stride which should be larger than or equal to the number of floats required to store the viewed type.

``` C++
/** A "view" onto an underlying array of floats that makes it look like an
 * array of the given C++ type.
 * 
 * The ViewedT type should have a constructor which takes a float* pointing to
 * the underlying storage.
 */
template<typename ViewedT>
class View
{
	private:
		float* m_data;
		int m_stride;
	public:
		View(float* data, int stride)
			: m_data(data),
			m_stride(stride)
		{ }
		/// Indexing operator.
		ViewedT operator[](int i)
		{
			return ViewedT(m_data + m_stride*i);
		}
};
```

With this definition, the type `View<RefVec3D>` represents an array which “looks like” 3D vectors, but has an external storage mechanism.
