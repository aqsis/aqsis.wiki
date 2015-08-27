# SharedPointers

## Using Boost's reference counted pointers

Using Boost's reference counted pointers are fairly straightforward once you've gotten the hang of them. The secret is knowing what pointers are “owning” pointers and what pointers are not. Read on for details…

## The old reference counting mechanism

The traditional way to implement reference counting for some class is to put a reference count in the class and adjust it every time a pointer is copied or deleted. A good example of this is the old Aqsis `CqRefCount` class:

``` C++
// Code simplified for ease of presentation
class CqRefCount
{
public:
	void AddRef()
	{
		++m_cReferences;
	}
	void Release()
	{
		if (--m_cReferences <= 0)
		delete this;
	}
 
private:
	TqInt m_cReferences;
};
```

We must then remember to maintain the reference count on every operation which affects the lifetime of a pointer.

``` C++
class CqSampleObject : public CqRefCount
{
	// Stuff
};
 
// Take a temporary copy of otherSampleObj
CqSampleObject* sampleObj = otherSampleObj;
sampleObj->AddRef();
sampleObj->doStuff();
 
// Release the pointer
sampleObj->Release();
```

You can also wrap up each pointer in a “smart pointer” class, which lets you avoid having to do the reference counting operations manually.

Boost also supports reference counting in this way using the `boost::intrusive_ptr` mechanism.

There are two main drawbacks to this technique. One is not a big deal for Aqsis, namely, that the object being controlled must store a reference count. If you control the definition of the object, you can put it in. If you use multiple inheritance, you should take care that only one reference count ends up in each final object. Judicious use of abstract base classes or virtual inheritance can help here.

The other small drawback is that it's hard to implement weak references using this approach. (You may want to read the section below on weak references if you don't know what they are.) It's possible, but the details are very tricky.

## The `shared_ptr` mechanism

The approach that `boost::shared_ptr` uses is to store the reference count in a separate object owned only by the pointer. The pointer itself looks like this:

``` C++
// Once again, simplified for ease of presentation.
template
class shared_ptr
{
private:
	T* px;
	sp_counted_base* pn;
};
 
struct sp_counted_base
{
	long use_count;
};
```

Using this structure, any object can be reference counted. Weak references are also easy to implement because you can store the extra data in the `sp_counted_base` object, which may outlive the object being referred to.

One drawback of using this scheme is that because the reference counting machinery is only available through a `shared_ptr` you can't get it through this. Boost's solution is to provide a base class which you can inherit from to give you access to it:

``` C++
template
class enable_shared_from_this
{
public:
	shared_ptr shared_from_this();
	const shared_ptr shared_from_this() const;
 
private:
	// The implementation is simple: Just a weak_ptr to
	// to this.
	weak_ptr _internal_weak_this;
};
```

### Weak pointers

Weak pointers are a very powerful mechanism for implementing complex data structures. A shared_ptr (or “strong pointer”) owns a reference to some object. When that reference count reaches zero (i.e. the last `shared_ptr` disappears), the object is freed. This causes problems, for example, in cyclic data structures, or in data structures which aren't naturally cyclic but where a cycle is needed as an implementation detail.

This happens in Aqsis, for example, in the implementation of CSG trees. Aqsis stores its CSG trees upside-down, so a node “owns” its parent. However, CSG nodes still need a pointer to their children. This cannot be an owning pointer, otherwise there would be a cycle in the graph and the tree would never get freed.

A `weak_ptr` is a non-owning pointer. If you need to access the object, it can be converted into a `shared_ptr` (as with `enable_shared_from_this` above). However, its main interesting feature is that when the object that it points to is destroyed (i.e. when the last `shared_ptr` disappears), the `weak_ptr` is automatically invalidated. Conceptually, it gets set to `NULL`. This is safer than a raw pointer because it cannot be used on an object which has been freed. In Aqsis, then, a CSG node holds an owning pointer to its parent and weak pointers to its children.

Weak pointers are actually quite rare. Generally if you have a pointer to an object, it's because you need access to the object that it points to. In those situations where you need them, however, you really need them.

### Using shared pointers

There are, in general, three places where you can hold a pointer to an object:

* As a member of a class.
* As a temporary variable on the stack or in a register.
* Passing as a parameter to a function or as the return value from a function.

(There's also static objects, but we'll ignore these for now.)

Moreover, there are three kinds of pointers available, and each of these mean something specific.

* Using a `boost::shared_ptr` means that you intend to manage the object's lifetime.
* Using a `boost::weak_ptr` means that you need a safe way to access the object, but don't mind if it goes away.
* Using raw C++ pointers means that you are making a deliberate statement that you are managing the object's lifetime.

Raw pointers are still very useful, even when reference counting, because they impose less overhead. Read on for some general guidelines on what to use where…

### Class members

If a class member is a pointer to some object, this is a statement that the class needs to access that object. Which kind of pointer you use is a statement about whether or not the class needs to manage the lifetime of the object pointed to.

Generally speaking, a class member should be a `shared_ptr`. It is also valid to use a `weak_ptr` in certain circumstances.

Making a class member a raw C++ pointer is only valid if this class is not responsible for managing the object's lifetime. (This can happen, for example, if any instance of the class is intended to be short-lived and hence the object pointed to will always outlive the member.)

The circumstances where you want `weak_ptr` are quite rare, as noted above. A situation like CSG tree nodes where cyclic references are an artifact of how the data structure is implemented is a classic situation.

### Temporary variables

A temporary variable pointer will generally be either a `shared_ptr` or a raw pointer.

A `shared_ptr` means that the function is managing some object's lifetime. A classic example of this is when creating an object:

``` C++
// This is good
boost::shared_ptr ptr(new CqSomeObject);
 
// This code should never EVER appear...
CqSomeObject* ptr = new CqSomeObject;
// ...because if an exception is thrown here, ptr will leak.
```

Raw pointers are also fair game if you know that the object pointed to will always outlive the variable. This is a common pattern:

``` C++
void doSomethingTo(const boost::shared_ptr& obj)
{
	if (obj->isDerivedObj())
	{
		// Perfectly safe.
		CqDerivedObj* derivedObj = static_cast(obj.get());
		derivedObj->doSomething();
	}
}
```

There are almost no situations where you need to store a `weak_ptr` on the stack. Think about it.
Function parameters and return values

A function parameter says that the function needs a certain value. This is also true of pointers.

This function needs to access some object through a pointer:

``` C++
void passMeAnObject(~CqObject* obj);
```

This function, on the other hand, needs to manage the object's lifetime:

``` C++
void passMeASharedPtr(const boost::shared_ptr& obj);
```

This form should be used, for example, if the function stores a reference to the object in some other object.

Oh, by the way, always pass a `shared_ptr` or a `weak_ptr` by reference, though you should never need to pass a `weak_ptr` to a function in practice.

Return values are similar. If the callee is not expected to manage the lifetime of an object, return a raw pointer. Otherwise, return a managed pointer.
