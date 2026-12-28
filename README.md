using System;
using System.Windows.Forms;

namespace StaffingSchedule;

internal static class Program
{
    [STAThread]
    private static void Main()
    {
        ApplicationConfiguration.Initialize();

        try
        {
            using var dialog = new OpenFileDialog
            {
                Title = "Выберите базу данных Access",
                Filter = "База Access (*.accdb)|*.accdb"
            };

            if (dialog.ShowDialog() != DialogResult.OK)
                return;

            var store = new DataStore(dialog.FileName);

            store.Initialize();

            Application.Run(new MainForm(store));
        }
        catch (Exception ex)
        {
            MessageBox.Show(
                ex.ToString(),
                "Ошибка запуска",
                MessageBoxButtons.OK,
                MessageBoxIcon.Error
            );
        }
    }
}
