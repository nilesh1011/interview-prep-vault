## API- Controller , Interface, Repository

### Controller :

```c#
 [Route("api/[controller]")]
[ApiController]
public class EmployeesController : ControllerBase
{
    private readonly IEmployeeRepository _employeeRepository;

    public EmployeesController(IEmployeeRepository employeeRepository)
    {
        _employeeRepository = employeeRepository;
    }

    // GET: api/employees
    [HttpGet]
    public async Task<ActionResult<IEnumerable<Employee>>> GetAll()
    {
        var employees = await _employeeRepository.GetAllAsync();
        return Ok(employees);
    }

    // GET: api/employees/5
    [HttpGet("{id}")]
    public async Task<ActionResult<Employee>> GetById(int id)
    {
        var emp = await _employeeRepository.GetByIdAsync(id);
        if (emp == null)
        {
            return NotFound();
        }

        return Ok(emp);
    }

    // POST: api/employees
    [HttpPost]
    public async Task<ActionResult<Employee>> Create(Employee emp)
    {
        await _employeeRepository.AddAsync(emp);
        return CreatedAtAction(nameof(GetById), new { id = emp.Id }, emp);
    }

    // PUT: api/employees/5
   [HttpPut("{id}")]
public async Task<ActionResult<Employee>> Update(int id, Employee emp)
{
    if (id != emp.Id) return BadRequest("ID mismatch");

    var existing = await _employeeRepository.GetByIdAsync(id);
    if (existing == null) return NotFound();

    existing.Name = emp.Name;
    existing.Email = emp.Email;
    existing.Department = emp.Department;
    existing.Salary = emp.Salary;

    await _employeeRepository.UpdateAsync(existing);

    return Ok(existing); // HTTP 200 with updated object in body
}

    // DELETE: api/employees/5
    [HttpDelete("{id}")]
    public async Task<IActionResult> Delete(int id)
    {
        var emp = await _employeeRepository.GetByIdAsync(id);
        if (emp == null)
        {
            return NotFound();
        }

        await _employeeRepository.DeleteByIdAsync(id);
        return NoContent();
    }
}

```

### Interface

```c#
//Interface   core/IEmployeeRepository.cs
 public interface IEmployeeRepository
 {
     Task<IEnumerable<Employee>> GetAllAsync();
     Task<Employee?> GetByIdAsync(int id);
     Task UpdateAsync(Employee employee);
     Task DeleteByIdAsync(int id);
     Task AddAsync(Employee employee);
 }
```

### Repository 

```c#
public class EmployeeRepository : IEmployeeRepository
{
    private readonly ApplicationDbContext _context;

    public EmployeeRepository(ApplicationDbContext context)
    {
        _context = context;
    }

    public async Task<IEnumerable<Employee>> GetAllAsync()
    {
        return await _context.Employees.ToListAsync();
    }

    public async Task<Employee?> GetByIdAsync(int id)
    {
        return await _context.Employees.FindAsync(id);
    }

    public async Task AddAsync(Employee employee)
    {
        await _context.Employees.AddAsync(employee);
        await _context.SaveChangesAsync();
    }

    public async Task UpdateAsync(Employee employee)
    {
        _context.Employees.Update(employee);
        await _context.SaveChangesAsync();
    }

    public async Task DeleteByIdAsync(int id)
    {
        var employee = await _context.Employees.FindAsync(id);
        if (employee != null)
        {
            _context.Employees.Remove(employee);
            await _context.SaveChangesAsync();
        }
    }
}

```

### Model 
```c#
//employees folder /Models/Employee.cs

    public class Employee
    {
        public int Id { get; set; }    
       [Required]
    [StringLength(100)]
    public string Name { get; set; } = string.Empty;

    [Required]
    [EmailAddress]
    public string Email { get; set; } = string.Empty;

    [Required]
    public string Department { get; set; } = string.Empty;

    [Range(0, 1000000)]
    public decimal Salary { get; set; }
    }
```

### Program.cs 

```c#

builder.Services.AddScoped<IEmployeeRepository, EmployeeRepository>();
