using System.Data;
using System.Data.OleDb;
using System.IO;

namespace StaffingSchedule;

internal sealed class DataStore
{
    public string DatabasePath { get; }

    public DataStore(string databasePath)
    {
        DatabasePath = databasePath;
    }

    private OleDbConnection OpenConnection()
    {
        if (!File.Exists(DatabasePath))
            throw new FileNotFoundException(
                "Файл базы Access не найден.",
                DatabasePath);

        Exception? lastError = null;

        foreach (string provider in new[]
        {
            "Microsoft.ACE.OLEDB.16.0",
            "Microsoft.ACE.OLEDB.12.0"
        })
        {
            try
            {
                var connection = new OleDbConnection(
                    $"Provider={provider};" +
                    $"Data Source={DatabasePath};" +
                    "Persist Security Info=False;");

                connection.Open();
                return connection;
            }
            catch (Exception ex)
            {
                lastError = ex;
            }
        }

        throw new InvalidOperationException(
            "Не найден Microsoft Access Database Engine.",
            lastError);
    }

    public void Initialize()
    {
        using var connection = OpenConnection();
    }

    private static string ConvertParameters(
        string sql,
        (string Name, object? Value)[] parameters)
    {
        foreach (var parameter in parameters)
            sql = sql.Replace(parameter.Name, "?");

        return sql;
    }

    private static void AddParameters(
        OleDbCommand command,
        (string Name, object? Value)[] parameters)
    {
        foreach (var parameter in parameters)
        {
            command.Parameters.AddWithValue(
                "?",
                parameter.Value ?? DBNull.Value);
        }
    }

    private static void AddValues(
        OleDbCommand command,
        object?[] values)
    {
        foreach (object? value in values)
        {
            command.Parameters.AddWithValue(
                "?",
                value ?? DBNull.Value);
        }
    }

    public DataTable Query(
        string sql,
        params (string Name, object? Value)[] parameters)
    {
        using var connection = OpenConnection();
        using var command = connection.CreateCommand();

        command.CommandText = ConvertParameters(sql, parameters);
        AddParameters(command, parameters);

        using var reader = command.ExecuteReader();

        var table = new DataTable();
        table.Load(reader);
        return table;
    }

    public int Execute(
        string sql,
        params (string Name, object? Value)[] parameters)
    {
        using var connection = OpenConnection();
        using var command = connection.CreateCommand();

        command.CommandText = ConvertParameters(sql, parameters);
        AddParameters(command, parameters);

        return command.ExecuteNonQuery();
    }

    public DataTable SavedSelect(
        string queryName,
        params object?[] values)
    {
        using var connection = OpenConnection();

        using var command = new OleDbCommand(
            queryName,
            connection)
        {
            CommandType = CommandType.StoredProcedure
        };

        AddValues(command, values);

        using var reader = command.ExecuteReader();

        var table = new DataTable();
        table.Load(reader);
        return table;
    }

    public int ExecuteSaved(
        string queryName,
        params object?[] values)
    {
        using var connection = OpenConnection();

        using var command = new OleDbCommand(
            queryName,
            connection)
        {
            CommandType = CommandType.StoredProcedure
        };

        AddValues(command, values);

        return command.ExecuteNonQuery();
    }

    public DataTable Departments() => Query("""
        SELECT
            Id AS [Код],
            [Name] AS [Подразделение],
            [Type] AS [Тип],
            HazardBonusPercent AS [Надбавка за вредность, %]
        FROM Departments
        ORDER BY [Name]
        """);

    public DataTable StaffUnits() => Query("""
        SELECT
            Id AS [Код],
            Title AS [Название должности],
            BaseSalary AS [Оклад, ₽],
            IrregularBonusPercent AS
                [Надбавка за ненормированный день, %],
            VacationDays AS [Отпуск, дней]
        FROM StaffUnits
        ORDER BY Title, Id
        """);

    public DataTable DepartmentChoices() => Query("""
        SELECT
            Id,
            [Name] AS [Name]
        FROM Departments
        ORDER BY [Name]
        """);

    public DataTable StaffChoices() => Query("""
        SELECT
            Id,
            Title & ' — ' &
            Format(BaseSalary, '0.00') & ' ₽' AS [Name]
        FROM StaffUnits
        ORDER BY Title, BaseSalary
        """);

    public DataTable Distribution(int? departmentId) => Query("""
        SELECT
            x.Id AS [Код распределения],
            x.DepartmentId AS [Код подразделения],
            x.StaffUnitId AS [Код штатной единицы],
            d.[Name] AS [Подразделение],
            d.[Type] AS [Тип подразделения],
            s.Title AS [Должность],
            s.BaseSalary AS [Оклад, ₽]
        FROM
            (Distribution AS x
            INNER JOIN Departments AS d
                ON d.Id = x.DepartmentId)
            INNER JOIN StaffUnits AS s
                ON s.Id = x.StaffUnitId
        WHERE (? IS NULL OR x.DepartmentId = ?)
        ORDER BY d.[Name], s.Title, x.Id
        """,
        ("$department", departmentId),
        ("$department", departmentId));

    public DataTable ReportStaffUnits() => Query("""
        SELECT
            Id AS [Код штатной единицы],
            Title AS [Название должности],
            BaseSalary AS [Должностной оклад, ₽],
            IrregularBonusPercent AS [Процент надбавки 2],
            VacationDays AS [Отпуск, дней]
        FROM StaffUnits
        ORDER BY Title, Id
        """);

    public DataTable ReportDistribution() => Query("""
        SELECT
            d.[Name] AS [Подразделение],
            d.[Type] AS [Тип подразделения],
            d.HazardBonusPercent AS [Процент надбавки 1],
            s.Title AS [Название должности],
            s.BaseSalary AS [Оклад, ₽],
            s.IrregularBonusPercent AS [Процент надбавки 2],
            s.VacationDays AS [Отпуск, дней],
            Round(
                s.BaseSalary *
                (1 + d.HazardBonusPercent / 100 +
                s.IrregularBonusPercent / 100), 2
            ) AS [Начислено, ₽],
            Round(
                s.BaseSalary *
                (1 + d.HazardBonusPercent / 100 +
                s.IrregularBonusPercent / 100) * 0.13, 2
            ) AS [НДФЛ 13%, ₽],
            Round(
                s.BaseSalary *
                (1 + d.HazardBonusPercent / 100 +
                s.IrregularBonusPercent / 100) * 0.87, 2
            ) AS [К выплате, ₽]
        FROM
            (Distribution AS x
            INNER JOIN Departments AS d
                ON d.Id = x.DepartmentId)
            INNER JOIN StaffUnits AS s
                ON s.Id = x.StaffUnitId
        ORDER BY d.[Name], s.Title, x.Id
        """);
}
