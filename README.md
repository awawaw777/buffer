using System;
using System.IO;
using System.Windows.Forms;

namespace StaffingSchedule;

internal static class Program
{
    [STAThread]
    private static void Main()
    {
        ApplicationConfiguration.Initialize();

        string template = Path.Combine(
            AppContext.BaseDirectory,
            "ШтатноеРасписание.accdb");

        string folder = Path.Combine(
            Environment.GetFolderPath(
                Environment.SpecialFolder.LocalApplicationData),
            "ШтатноеРасписание");

        Directory.CreateDirectory(folder);

        string database = Path.Combine(
            folder,
            "ШтатноеРасписание.accdb");

        if (!File.Exists(database))
            File.Copy(template, database);

        try
        {
            var store = new DataStore(database);
            store.Initialize();

            Application.Run(new MainForm(store));
        }
        catch (Exception ex)
        {
            MessageBox.Show(
                $"Не удалось запустить приложение.\n\n{ex.Message}",
                "Ошибка запуска",
                MessageBoxButtons.OK,
                MessageBoxIcon.Error);
        }
    }
}
